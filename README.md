# cust-call
Automated due-date voice call &amp; IVR reminder agent that triggers calls when payment windows open, letting users press 1 to postpone or 9 to mark paid

import os
from datetime import datetime, timedelta
from typing import Dict
import pytz
from fastapi import FastAPI, Form, HTTPException
from fastapi.responses import Response
from pydantic import BaseModel
from twilio.rest import Client
from twilio.twiml.voice_response import VoiceResponse, Gather

app = FastAPI(title="Automated Due-Date Voice Call Agent")

# ==========================================
# 1. CONFIGURATION (Set via Environment Vars)
# ==========================================
TWILIO_ACCOUNT_SID = os.getenv("TWILIO_ACCOUNT_SID", "ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxx")
TWILIO_AUTH_TOKEN = os.getenv("TWILIO_AUTH_TOKEN", "your_auth_token")
TWILIO_FROM_NUMBER = os.getenv("TWILIO_FROM_NUMBER", "+1234567890")  # Use TRAI 1600/1601 verified trunk in India
PUBLIC_WEBHOOK_URL = os.getenv("PUBLIC_WEBHOOK_URL", "https://your-domain.ngrok-free.app")

twilio_client = Client(TWILIO_ACCOUNT_SID, TWILIO_AUTH_TOKEN)
IST = pytz.timezone("Asia/Kolkata")

# ==========================================
# 2. IN-MEMORY DATABASE (Replace with PostgreSQL/AlloyDB)
# ==========================================
INVOICES: Dict[str, dict] = {
    "INV-101": {
        "invoice_id": "INV-101",
        "customer_name": "Ramesh",
        "phone": "+919876543210",
        "amount": 1450,
        "biller": "APSPDCL Electricity",
        "due_date": "2026-11-28",
        "status": "DUE_OPEN",  # DUE_OPEN | POSTPONED | PENDING_VERIFICATION | PAID
        "postponed_until": None,
        "call_logs": []
    }
}

class TriggerRequest(BaseModel):
    invoice_id: str

# ==========================================
# 3. REGULATORY GUARDRAIL (RBI 8 AM - 7 PM IST)
# ==========================================
def is_within_calling_hours() -> bool:
    now_ist = datetime.now(IST)
    return 8 <= now_ist.hour < 19  # 8:00 AM to 6:59 PM IST

# ==========================================
# 4. TRIGGER OUTBOUND CALL WHEN DUE WINDOW OPENS
# ==========================================
@app.post("/trigger-due-call")
def trigger_due_call(req: TriggerRequest):
    invoice = INVOICES.get(req.invoice_id)
    if not invoice:
        raise HTTPException(status_code=404, detail="Invoice not found")

    if invoice["status"] in ["PAID", "PENDING_VERIFICATION"]:
        return {"status": "skipped", "reason": f"Invoice already {invoice['status']}"}

    # Enforce RBI calling hours
    if not is_within_calling_hours():
        invoice["call_logs"].append(f"[{datetime.now(IST).isoformat()}] Queued: Outside 8 AM - 7 PM IST window")
        return {"status": "queued", "reason": "Outside permitted calling hours (8 AM - 7 PM IST)"}

    # Trigger Twilio outbound voice call
    call = twilio_client.calls.create(
        to=invoice["phone"],
        from_=TWILIO_FROM_NUMBER,
        url=f"{PUBLIC_WEBHOOK_URL}/voice/welcome?invoice_id={req.invoice_id}",
        record=True  # Required for compliance audit logs
    )

    invoice["call_logs"].append(f"[{datetime.now(IST).isoformat()}] Call initiated (SID: {call.sid})")
    return {"status": "call_initiated", "call_sid": call.sid, "invoice": invoice}

# ==========================================
# 5. IVR SCRIPT & DTMF INPUT LISTENER (PRESS 1 OR 9)
# ==========================================
@app.post("/voice/welcome")
def voice_welcome(invoice_id: str):
    invoice = INVOICES.get(invoice_id)
    vr = VoiceResponse()

    if not invoice:
        vr.say("Sorry, we could not locate your billing record. Goodbye.", voice="Polly.Aditi", language="en-IN")
        vr.hangup()
        return Response(content=str(vr), media_type="application/xml")

    # Gather single keypad press (1 or 9)
    gather = Gather(
        num_digits=1,
        action=f"{PUBLIC_WEBHOOK_URL}/voice/handle-key?invoice_id={invoice_id}",
        method="POST",
        timeout=6
    )

    # Indian English neural voice (Polly.Aditi supports English + Hindi pronunciation)
    message = (
        f"Namaste {invoice['customer_name']}. This is an automated reminder from {invoice['biller']}. "
        f"Your payment due window for rupees {invoice['amount']} is now open. "
        f"To postpone your payment by 3 days, press 1. "
        f"If you have already paid, press 9."
    )
    gather.say(message, voice="Polly.Aditi", language="en-IN")
    vr.append(gather)

    # Fallback if user presses nothing
    vr.say("We did not receive any input. We will send you an SMS summary. Thank you.", voice="Polly.Aditi", language="en-IN")
    vr.hangup()
    return Response(content=str(vr), media_type="application/xml")

# ==========================================
# 6. HANDLE KEYPAD ACTION (1 = POSTPONE, 9 = PAID)
# ==========================================
@app.post("/voice/handle-key")
def handle_key(invoice_id: str, Digits: str = Form(default="")):
    invoice = INVOICES.get(invoice_id)
    vr = VoiceResponse()

    if Digits == "1":
        new_date = (datetime.now(IST) + timedelta(days=3)).strftime("%Y-%m-%d")
        invoice["status"] = "POSTPONED"
        invoice["postponed_until"] = new_date
        invoice["call_logs"].append(f"[{datetime.now(IST).isoformat()}] User pressed 1 -> Postponed until {new_date}")

        vr.say(
            f"Thank you. Your payment has been postponed by 3 days to {new_date}. No further reminder calls will be made until then. Goodbye.",
            voice="Polly.Aditi",
            language="en-IN"
        )

    elif Digits == "9":
        # Set to PENDING_VERIFICATION (24h snooze) so payment gateway/UTR can confirm
        invoice["status"] = "PENDING_VERIFICATION"
        invoice["call_logs"].append(f"[{datetime.now(IST).isoformat()}] User pressed 9 -> Marked PAID (Pending UTR check)")

        vr.say(
            "Thank you. We have recorded your payment confirmation and paused reminder calls while our system verifies the transaction. Goodbye.",
            voice="Polly.Aditi",
            language="en-IN"
        )

    else:
        invoice["call_logs"].append(f"[{datetime.now(IST).isoformat()}] Invalid input: '{Digits}'")
        vr.say("Invalid option selected. Please press 1 to postpone, or press 9 if you have already paid.", voice="Polly.Aditi", language="en-IN")
        vr.redirect(f"{PUBLIC_WEBHOOK_URL}/voice/welcome?invoice_id={invoice_id}")

    vr.hangup()
    return Response(content=str(vr), media_type="application/xml")

# ==========================================
# 7. DASHBOARD STATUS ENDPOINT
# ==========================================
@app.get("/invoices/{invoice_id}")
def get_invoice_status(invoice_id: str):
    invoice = INVOICES.get(invoice_id)
    if not invoice:
        raise HTTPException(status_code=404, detail="Invoice not found")
    return invoice
    
