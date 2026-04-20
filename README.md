# Program 9a - Session Tracking Servlet

## Objective
Develop a servlet program to demonstrate session tracking using HttpSession.

## Files
- SessionTrackingServlet.java

## Source Code
- Servlet: https://github.com/musabnova/Program9a/blob/master/src/main/java/com/sessiontracking/SessionTrackingServlet.java

## Concept Used
- HttpSession
- Session creation
- Session attributes
- Session tracking across multiple requests

## How it Works
- When user visits the page, a session is created
- Session ID is generated
- Visit count is stored in session
- Each refresh increases visit count

## How to Run
1. Deploy project on Apache Tomcat
2. Open browser:
   http://localhost:8080/Program9a/SessionTrackingServlet
3. Refresh page to see visit count increase

## Output

### Session Output
<img src="https://github.com/musabnova/Program9a/blob/master/1.png" width="400"/>

## Result
Session is created successfully and visit count is maintained using HttpSession.
