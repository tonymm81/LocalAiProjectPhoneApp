1. When app is opened, this view should let the user pickup the agent. where user wants to communicate.  Adding a tooltip or help text to explain why the title is needed (e.g., for organizing conversations).

2. When agent is chosen, next window shos that continue existing conversation or start a new. 

3.

3.1. When starting new, conversation title name is requider from user and after typing the title application mows to Promp view.

3.2 If user choose continue existing, then application shows the existing conversations from server and allow user to choose existin conversation title. When title is choxen, application moves to prompt view.

4. In promp view there is:
4.1 text input field with text write your prompt. Adding a character counter or auto-saving if the prompt is long.

4.2 there is buttons, agents, history, analytics, send prompt, cancel, clear response, update&upgrade, shutdown and exit.  Use icons + text for buttons to improve scannability and usability on mobile.

4.3 there is also view, where ai model answer is show.

4.4 if user hit agents button, application goes back to start and let the user pick up the agent and user path goes to 1,2 and 3 path.Adding a back button or breadcrumb navigation to help users understand where they are in the flow.

4.5 if user hit history button, history view opens and there user  can delete chosen conversations in choosed agent. Adding a confirmation dialog before deletion.

4.6 if user press the analytics button, new view opens and there will be visible the status from this ongoing  conversation

4.7 If user hits the send prompt then the prompt will send to chosen angent endpoint

4.8 if user hit cancel button, the cancel request is sended to server.

4.9 Wen program is waiting ai model answer, the program opens a widget where is server stats printed out and wen agent has generated the answer, this widget closes automaticcly. Adding a progress indicator or loading animation to indicate that the AI is working.

4.10 Clear responce button just clear the prompt answer window.

4.11 update&upgrade buttons sends requerst to server just updating the server.

4.12 shutdown server is sending shutdonw request to server. Adding a confirmation dialog before performing these actions.

4.13 exit just close the application. Adding a confirmation dialog before performing these actions.

4.14 sending prompt should open widget popup what takes server detais from endpoint SERVER_STATS_URL and update it every 3 seconds. Adding a close button or auto-close after a certain time if the user doesn't interact.


All themes has to be dark, no light themes allowed.