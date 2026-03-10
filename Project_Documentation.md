Project Documentation

1. Project Title
**Chatbot for Student Queries**

2. Problem Statement
College administration offices are frequently overwhelmed by routine queries from students and parents regarding admissions, fee structures, courses, and facilities. This manual handling of identical questions consumes valuable human resources and time. Furthermore, students face delays in receiving critical information outside of regular office hours. There is a clear need for an automated, 24/7 accessible system to address these queries efficiently.

3. Objective
- To develop an intuitive web-based chat interface for user interaction.
- To build a backend system that can process natural language questions using NLP concepts like tokenization and lemmatization.
- To provide instant, accurate responses to common college-related queries.
- To create a scalable knowledge base that can be easily updated.

4. Tools & Technologies Used
- Programming Language: Python 3
- Web Framework: Flask
- NLP Library: NLTK (Natural Language Toolkit)
- Frontend: HTML5, CSS3, Vanilla JavaScript
- Data Format: JSON (for knowledge base)

5. System Flow / Algorithm

System Flow
1. User enters a query on the frontend chat interface.
2. The frontend sends the query to the Flask backend via an AJAX POST request.
3. The backend processes the message using the NLP engine (tokenization and lemmatization).
4. The processed message is compared against predefined intents in the JSON knowledge base.
5. The system calculates the best match using a word overlap scoring algorithm.
6. A response is selected from the matching intent and returned to the frontend.
7. The frontend displays the response in the chat window.

Algorithm
1. **Start**
2. Load `qa_pairs.json` into memory.
3. Receive user message string from the HTTP request payload.
4. **Tokenize** the string into words.
5. **Lemmatize** tokens to their base forms using `WordNetLemmatizer`.
6. Initialize score for each possible intent category to 0.
7. Iterate through all patterns of each intent class:
   - Find common words between user input and pattern.
   - Increment intent score by the number of matches.
8. Find the intent with the Maximum Score.
9. If Maximum Score > 0, pick a random response from that intent. Else, pick the default fallback response.
10. Return the response as JSON.
11. **End**

6. Implementation Steps
1. **Environment Setup**: Install Python and necessary libraries (`flask`, `nltk`). Download NLTK datasets (`punkt`, `wordnet`).
2. **Knowledge Base Creation**: Create a `qa_pairs.json` file defining intents, sample user queries (patterns), and corresponding bot answers (responses).
3. **NLP Logic Setup**: Implement `chatbot_logic.py` to tokenize, lemmatize, and score user input against the patterns.
4. **Backend Development**: Set up a Flask server (`app.py`) with routes to serve the UI (`/`) and handle chat requests (`/get_response`).
5. **Frontend Development**: Create the user interface using HTML/CSS. Implement JavaScript to handle user input, display messages dynamically, and make asynchronous API calls to the backend.
6. **Testing & Refinement**: Run the server, test various user inputs, verify correct intent matching, and refine the dataset and NLP logic as needed.

7. Output Screenshots

Screenshot 1: Main Chat Interface








Screenshot 2: Chatting with the Bot





8. Conclusion

The "Chatbot for Student Queries" successfully demonstrates the practical application of Natural Language Processing and web development. By combining a lightweight Flask backend with a responsive frontend design, the project provides a highly interactive and user-friendly automated assistant capable of managing routine inquiries efficiently. This significantly reduces the administrative burden and improves students' access to information.
