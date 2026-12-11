import json

from datetime import date
from email_service import OutlookEmailService


with open(
    "performance_output.json",
    "r",
    encoding="utf-8"
) as file:

    data = json.load(file)


# Pick one RM for testing
rm = data[0] if isinstance(data, list) else data

psid = rm["rm_details"]["psid"]

# Use your own approved corporate email
# for the initial test.
rm["rm_details"]["email"] = (
    "YOUR_CORPORATE_EMAIL"
)

email_service = OutlookEmailService()

email_service.prepare_or_send_email(
    workbook_path=(
        f"output/generated_templates/{psid}.xlsx"
    ),
    rm_data=rm,
    report_date=date(2026, 11, 30),
    send_email=False,
    display_email=True
)
