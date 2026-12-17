# Use Case – WhatsApp AI Customer Support System

**Student Name:** Kaibo

**Business Need:** Limited Customer Service Availability Through WhatsApp

## 1. Use Case Name
Customer Enquiries Through AI and WhatsApp

## 2. Description
This use case explains how customers can ask questions through the web application or WhatsApp and receive assistance from an AI chatbot. Customers can access their own enquiries and order information, while staff can view incoming conversations, reply to customers and take over conversations by turning off the AI for individual chats.

## 3. Actors
- Primary Actors: Customer, Customer Service Staff
- Supporting Actors: AI Chatbot, WhatsApp Business

## 4. Preconditions
- The web application is connected to the AI chatbot and WhatsApp Business.
- Customers and staff can access their respective accounts.
- Customer and order information is stored in the system.
- Staff have permission to access and manage customer enquiries.

## 5. Trigger
A customer sends a question through the web application or WhatsApp.

## 6. Main Flow
1. Customer logs in to the web application or sends a message through WhatsApp.
2. System identifies the customer using their account or registered WhatsApp number.
3. System verifies the customer's identity before allowing access to private order information.
4. AI chatbot receives and analyses the customer's question.
5. If the question involves an order, the system retrieves only the verified customer's order information.
6. AI generates an appropriate response.
7. Customer receives the response through the web application or WhatsApp.

## 7. Alternative Flows

**A1: Customer Requires Staff Assistance**
1. Customer requests assistance from a staff member.
2. Staff receives a notification about the enquiry.
3. Staff opens the conversation through the staff dashboard.
4. Staff takes over the conversation and disables the AI for that chat.
5. Staff replies directly to the customer.

**A2: Customer Identity Cannot Be Verified**
1. System cannot verify the customer's identity.
2. System prevents access to private order information.
3. Customer is asked to log in or complete identity verification.

**A3: Staff Resumes AI Assistance**
1. Staff finishes handling the enquiry.
2. Staff re-enables the AI chatbot for the conversation.
3. AI resumes responding to subsequent customer messages.

## 8. Postconditions
- Customer enquiries and conversations are recorded in the system.
- Customers can only access their own verified order information.
- Staff can manually handle enquiries when AI assistance is disabled.
- AI assistance can be resumed after staff finish handling a conversation.

## 9. Expected Benefits
- Provides customer support through WhatsApp and the web application.
