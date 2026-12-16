Use Case – Standardised Customer Service and Multilingual Communication
Student Name: Zi Ming
Business Need: Standardised Customer Service and Multilingual Communication
Use Case ID: UC-01
1. Use Case Name

Receive Customer Support in Preferred Language

2. Description

This use case explains how customers can ask questions about 8A Optical Lens products and services and receive consistent answers in their preferred language using an AI-assisted customer service system. The system answers from a centralised company knowledge base. If the AI cannot give a verified answer, or the customer needs more help, the customer can ask to talk to customer service staff.

Channel: Web-based chat. [If your problem statement asks for a voice or WhatsApp channel, add one sentence on how this flow applies to it.]

Centralised company knowledge base:

Standardised answers to frequently asked questions.
A pre-set question database with verified answers.
Multilingual support in English, Mandarin, Malay and Tamil.
Translation of customer questions and responses.

Prototype scope: The prototype demonstrates the knowledge base with pre-set support questions (for example, "How should I clean my optical lenses?"). Translations shown in the prototype are examples, not live translation. Free-text questions are outside the prototype scope. [Confirm this with your team or tutor.]

3. Actors
Primary Actor: Customer – a person who wants to ask about 8A Optical Lens products and services and prefers English, Mandarin, Malay or Tamil.
Supporting Actors:
AI Assistant – matches questions to the knowledge base and presents verified answers only.
Customer Service Staff – handle enquiries the AI cannot answer or the customer escalates.
4. Preconditions
The customer can access the customer service system.
The centralised knowledge base contains pre-set questions with verified standard answers.
Questions and answers are available in the supported languages (English, Mandarin, Malay and Tamil).
5. Trigger

The customer wants to ask a question about 8A Optical Lens products or services.

6. Main Flow
The customer opens the customer service system.
The customer selects their preferred language.
The customer selects a pre-set support question.
The AI assistant receives the question and matches it to the pre-set question database.
The system searches the centralised knowledge base for the verified standard answer.
The AI prepares the answer using only the verified information.
The answer is displayed in the customer's preferred language, with translations of the question and answer.
The customer reads the answer.
7. Alternative Flows
A1: Answer Not Found
The AI cannot match the question to a verified answer (at step 5). For example, repair status depends on the customer's service record, which the knowledge base does not hold.
The system informs the customer that it cannot provide a confirmed answer and does not guess.
The customer selects Talk to a person, or selects Try another question to return to the chat.
If the customer selects Talk to a person, the enquiry is passed to customer service staff (continue at A2 step 3).
A2: Customer Needs More Help
After reading the answer (step 8), the customer needs more help.
The customer selects Talk to a person.
The enquiry is passed to customer service staff.
The system confirms that the enquiry has been submitted and shows the status "Pending Human Assistance".
The customer can return to the chat or start over.
8. Exception Flows
E1: System Unavailable
The AI assistant or knowledge base cannot be reached when the customer selects a question.
The system tells the customer that the service is temporarily unavailable and offers to pass the enquiry to customer service staff.
If the customer accepts, continue at A2 step 3.
E2: Language Changed During the Conversation
The customer changes the language from the language control in the header.
The system shows later questions and answers in the new language and keeps the conversation available.
9. Postconditions
Success: The customer receives a verified standard answer in their preferred language.
A1 / A2 / E1: The enquiry is passed to customer service staff with the status "Pending Human Assistance", and the customer knows that staff will follow up.
All flows: Answers use consistent company information from the centralised knowledge base, and the AI does not provide unverified information.
10. Expected Benefits
Provides consistent, standardised answers to customer enquiries.
Reduces language barriers and misunderstandings.
Improves customer satisfaction.
Reduces repetitive explanations by staff.
11. Traceability to Prototype
Use case step	Prototype screen
Main 1–2: Open system, select language	Screen 01 – Welcome & Language
Main 3: Select a pre-set question	Screen 02 – Customer support chat
Main 4–6: Match question, search knowledge base, prepare answer	Screen 03 – Verified knowledge search
Main 7–8: Answer and translations shown and read	Screen 04 – AI response
A1: Answer not found	Screen A1 – Answer not found
A2 and A1 step 4: Talk to a person	Screen A2 – Human assistance [add the "Pending Human Assistance" status, which the final prototype does not show yet]
E2	Language control in the header (partly shown)
12. AI Collaboration Record

The entries below are based on my review of the final prototype. [Edit anything that does not match what you actually did.]

AI tools used
ChatGPT: Developed the original use case and improved the wireframe requirements and prompts. [Confirm.]
Figma Make: Generated the low-fidelity wireframe, refined it, built the high-fidelity interactive prototype, and added the knowledge base, pre-set questions and translation examples.
Claude: Reviewed my use case and prototype against the module rubric and brief, helped me evaluate the AI output, and drafted the revised wording of this document and of my AI Collaboration & Refinement Log.
AI-assisted sections
Section	AI tool	What the AI did
1–10 (original draft)	ChatGPT	[Describe, for example: drafted the actors, main flow and A1/A2 flows from my business need]
2, 4, 6–9, 11 (revisions)	Claude	Suggested and drafted: channel line, clearer A2 trigger, A1 step 4, exception flows E1 and E2, postconditions, traceability table, and the knowledge base description (features supplied by me)
Prototype screens	Figma Make	Generated and refined all screens from my use case prompts
How the AI output was evaluated, modified or rejected
Issue found in AI output	Decision	Reason
Iteration 1 showed an AI answer and a "processing" indicator on the same chat screen	Modified	The two states contradict each other. The final prototype separates the chat, search and response screens
No return paths from the chat-related screens	Modified	The final prototype has Back to chat, Try another question and Start over
Only English content in Iteration 1	Modified	The final prototype shows all four language options and Mandarin, Malay and Tamil translations of the question and answer
Reference number added to the human assistance screen, not in my use case	Rejected	The final prototype does not include it
