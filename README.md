
import logging

from datetime import date

from main import PerformanceExtractor
from employee_lookup import EmployeeLookup
from template_generator import TemplateGenerator
from email_service import OutlookEmailService


logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)


REPORT_DATE = date(2026, 11, 30)

SEND_EMAIL = False
DISPLAY_EMAIL = True

# Keep True until testing is completed.
TEST_MODE = True

TEST_EMAIL = "YOUR_CORPORATE_EMAIL"


def main():

    extractor = PerformanceExtractor()

    try:

        rm_records = extractor.extract_all()

    finally:

        extractor.close()

    employee_lookup = EmployeeLookup()

    rm_records = employee_lookup.enrich_all(
        rm_records
    )

    template_generator = TemplateGenerator()

    email_service = OutlookEmailService(
        sheet_name=template_generator.config[
            "sheet_name"
        ],
        render_range=template_generator.config[
            "render_range"
        ]
    )

    # Only process one RM during testing.
    if TEST_MODE:

        rm_records = rm_records[:1]

    for rm in rm_records:

        if TEST_MODE:

            rm["rm_details"]["email"] = TEST_EMAIL

        workbook_path = template_generator.generate(
            rm_data=rm,
            month=REPORT_DATE.strftime("%b")
        )

        email_service.prepare_or_send_email(
            workbook_path=workbook_path,
            rm_data=rm,
            report_date=REPORT_DATE,
            send_email=SEND_EMAIL and not TEST_MODE,
            display_email=DISPLAY_EMAIL
        )

    print("Automation completed.")


if __name__ == "__main__":
    main()
