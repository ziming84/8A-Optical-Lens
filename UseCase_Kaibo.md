# Use Case – Limited Customer Service Availability Through WhatsApp

**Student Name:** Kaibo

**Business Need:** Limited Customer Service Availability Through WhatsApp

## 1. Use Case Name
Receive Automated Customer Support Through WhatsApp

## 2. Description
This use case explains how customers can contact 8A Optical Lens through WhatsApp and receive immediate assistance from an AI-powered chatbot. The chatbot responds to common enquiries using the company's updated information and forwards complicated enquiries to customer service staff when human assistance is required.

## 3. Actors
- Primary Actor: Customer
- Supporting Actors: WhatsApp Business, AI Chatbot, Customer Service Staff

## 4. Preconditions
- The customer has access to WhatsApp.
- 8A Optical Lens has an active WhatsApp Business account connected to the AI chatbot.
- The chatbot has read-only access to the company's updated information database.
- Customer service staff can receive notifications and follow up on forwarded enquiries.

## 5. Trigger
The customer sends a WhatsApp message to 8A Optical Lens to ask a question or request assistance.

## 6. Main Flow
1. The customer opens WhatsApp and sends a message to 8A Optical Lens.
2. WhatsApp Business receives the customer's message and forwards it to the AI chatbot.
3. The AI chatbot receives and analyses the message.
4. The chatbot identifies the purpose of the customer's enquiry.
5. The chatbot retrieves relevant information from the company's database.
6. The chatbot generates an appropriate response using the retrieved information.
7. The system sends the response to the customer through WhatsApp.
8. The customer receives and reads the response.

## 7. Alternative Flows

**A1: Information Not Found**
1. The chatbot cannot find the required information in the company's database.
2. The chatbot informs the customer that it cannot provide a confirmed answer.
3. The customer can request human assistance.

**A2: Complicated Enquiry**
1. The chatbot identifies that the enquiry requires human assistance.
2. The chatbot informs the customer that their enquiry will be forwarded to staff.
3. The system records the enquiry and notifies customer service staff.
4. Staff review the enquiry and follow up with the customer when available.

**A3: Customer Requests Human Assistance**
1. The customer requests to speak to a staff member.
2. The chatbot acknowledges the request.
3. The system forwards the enquiry to customer service staff for follow-up.

## 8. Postconditions
- The customer receives an automated response through WhatsApp when the required information is available.
- Complicated or unresolved enquiries are forwarded to customer service staff.
- The chatbot retrieves company information without modifying existing company records.

## 9. Expected Benefits
- Provides customer support beyond normal business hours.
- Reduces customer waiting time for basic enquiries.
- Reduces repetitive work for customer service staff.
- Ensures complicated enquiries are forwarded to the appropriate staff.
- Prevents accidental changes to company information by limiting the chatbot to read-only access.
