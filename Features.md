Flying Fleet is a .Net Core-based web application designed to manage complex operations related to aircraft, flights, flight schools, maintenance, and financial transactions.

## Aviation & Fleet Management
- Aircraft Management: Tools for managing aircraft fleets, including aircraft models, specific aircraft details, and technical logs (TechLogController).
- Maintenance Tracking: Capabilities for managing aircraft logs and maintenance records to ensure airworthiness.

## Flight Operations & Logistics
- Flight Activity Management: Handling various types of flight activities and movement tracking (MovementsController, FlightActivityTypesController).
- Reservations & Scheduling: A system for managing reservations, reservation types, and integrated calendars for scheduling flights or maintenance tasks.
- Logistics Tracking: Managing the movement and status of aircraft and related operational data.

## Financial & Billing Services
- The software solution has extensive features for handling complex financial transactions and billing.
- Support for generating bills, managing remote service billing, and handling various transaction types.
- Payment Integrations: Integration with payment processors like Mollie and support for Swiss QR Bills.
- Financial Compliance: Support for electronic invoicing standards such as ZUGFeRD.

## Content & Information Management
- Document Management: A centralized system for managing technical documents, instructions, and manuals (DocumentsController, InstructionsController).
- Information Portal: Features for managing news, and events, serving as a knowledge base for pilots.
- Instructional Content: Managing different types of instructional materials and AFM.

## System Administration & Security
- User & Access Control: Robust authentication and authorization system, including role-based access control (RBAC) and support for Google Authenticator (2FA).
- System Monitoring: Tools for diagnostic checks, action history logging, and monitoring scheduled tasks.
- Data Management: Automated backup controllers and integration with various data storage formats (Excel, XML, etc.).
