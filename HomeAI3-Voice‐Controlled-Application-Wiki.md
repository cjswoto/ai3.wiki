<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>SLACKER IT - AI3 Voice-Controlled Application Wiki</title>
</head>
<body>

<h1>AI3 Voice-Controlled Application Wiki</h1>

<h2>Overview</h2>
<p>
  The AI3 application is a Python-based voice-controlled system that uses speech recognition and text-to-speech to interact with users via voice commands. It features a Tkinter graphical interface, integrates natural language processing and web automation, and uses a pre-trained language model (GPT-Neo) to generate responses. The application listens for specific voice commands (for example, saying "AI3") and executes actions such as browsing to a URL, submitting prompts, or switching voices/models.
</p>

<h2>Key Features</h2>
<ul>
  <li><strong>Voice Wake-Up and Command Recognition:</strong> Starts in a “sleeping” state until the wake-up command is spoken.</li>
  <li><strong>Text-to-Speech:</strong> Uses pyttsx3 to convert text messages into audible speech.</li>
  <li><strong>Speech Recognition:</strong> Utilizes the SpeechRecognition library to capture and interpret voice commands.</li>
  <li><strong>Graphical User Interface:</strong> Built with Tkinter to display status messages, prompt input, response output, and logs.</li>
  <li><strong>Web Automation and Response Generation:</strong> Uses Playwright for web browsing actions and Hugging Face Transformers (GPT-Neo) for generating responses.</li>
  <li><strong>Dynamic Command Handling:</strong> Loads command logic from an external JSON file (<code>command_logic.json</code>) that maps specific voice commands to actions.</li>
</ul>

<h2>Dependencies & Installation</h2>
<p>
  Before running the application, ensure you have all the required dependencies installed in your virtual environment. Use the following pip commands:
</p>
<pre>
pip install SpeechRecognition
pip install pyttsx3
pip install transformers
pip install torch
pip install playwright
pip install Pillow
</pre>
<p>
  After installing Playwright, install the necessary browser binaries with:
</p>
<pre>
playwright install
</pre>

<h2>Architecture & Components</h2>
<ol>
  <li>
    <strong>Voice Processing and TTS:</strong>
    <ul>
      <li><code>SpeechRecognition</code> captures audio from your microphone and converts it to text using Google’s speech API.</li>
      <li><code>pyttsx3</code> converts text into speech for auditory feedback.</li>
    </ul>
  </li>
  <li>
    <strong>Graphical User Interface (GUI):</strong>
    <ul>
      <li>Built using Tkinter, the interface includes a status label, prompt entry area, response display, and log area.</li>
      <li>It shows a startup message indicating that the system is “Currently sleeping.”</li>
    </ul>
  </li>
  <li>
    <strong>Command Logic:</strong>
    <ul>
      <li>The system reads an external JSON file (<code>command_logic.json</code>) that defines each available voice command, its associated action, status message, and next mode.</li>
      <li>This enables flexible mapping of spoken phrases (e.g., "ai3 submit prompt", "ai3 next voice") to specific behaviors.</li>
    </ul>
  </li>
  <li>
    <strong>Response Generation and Web Automation:</strong>
    <ul>
      <li>Loads a pre-trained language model (GPT-Neo) and its tokenizer to generate responses from user prompts.</li>
      <li>Uses Playwright and Python’s <code>webbrowser</code> module to automate web navigation based on commands.</li>
    </ul>
  </li>
</ol>

<h2>User Guide</h2>
<p>
  This section provides detailed instructions on setting up and using the AI3 application.
</p>

<h3>Pre-requisites</h3>
<ul>
  <li>Ensure your computer’s microphone is properly connected and configured.</li>
  <li>Install all required dependencies using the pip commands listed above.</li>
  <li>Make sure there is no local file named <code>speech_recognition.py</code> in your project directory to avoid import conflicts.</li>
</ul>

<h3>Launching the Application</h3>
<ol>
  <li>Open a terminal or your preferred Python IDE.</li>
  <li>Activate your virtual environment if it is not already active.</li>
  <li>Run the main script (for example, <code>AI3v19.py</code>) using:
    <br><code>python AI3v19.py</code>
  </li>
  <li>The GUI will open with a status message reading:
    <br><em>"Currently sleeping. Say 'AI3' to wake up or 'ChatGPT' to open the chat."</em>
  </li>
</ol>

<h3>Using Voice Commands</h3>
<ol>
  <li>
    <strong>Waking Up the System:</strong>
    <ul>
      <li>Speak the wake-up word <strong>"AI3"</strong> clearly into your microphone. This switches the system from “monitor” mode to an active state ready to receive further commands.</li>
    </ul>
  </li>
  <li>
    <strong>Submitting a Prompt:</strong>
    <ul>
      <li>Say <strong>"ai3 submit prompt"</strong> to capture the text entered in the prompt area and have the system process it. The generated response will be displayed and spoken aloud.</li>
    </ul>
  </li>
  <li>
    <strong>Switching Voices and Models:</strong>
    <ul>
      <li>Say <strong>"ai3 next voice"</strong> to cycle through the available text-to-speech voices.</li>
      <li>Say <strong>"ai3 next model"</strong> to switch between different language models (for example, among GPT-Neo variants).</li>
    </ul>
  </li>
  <li>
    <strong>Browsing Mode:</strong>
    <ul>
      <li>Say <strong>"ai3 go to"</strong> to enter browsing mode. The system will listen for a website name and then navigate to the corresponding URL (e.g., "ai3 go to wikipedia" opens "https://www.wikipedia").</li>
      <li>To exit browsing mode, say <strong>"ai3 exit"</strong>.</li>
    </ul>
  </li>
  <li>
    <strong>Opening ChatGPT:</strong>
    <ul>
      <li>Say <strong>"ai3 open gpt"</strong> to open ChatGPT in your default web browser.</li>
    </ul>
  </li>
  <li>
    <strong>Recording a Message:</strong>
    <ul>
      <li>Say <strong>"ai3 record message"</strong> (or "ai3 record") to begin recording, which updates the status and transitions the system into a listening state.</li>
    </ul>
  </li>
  <li>
    <strong>Closing the Application:</strong>
    <ul>
      <li>Say <strong>"ai3 close app"</strong> (or "ai3 close") to terminate the application.</li>
    </ul>
  </li>
</ol>

<h2>Troubleshooting</h2>
<ul>
  <li>
    <strong>Module Attribute Error:</strong>  
    If you receive an error such as 
    <br><code>AttributeError: module 'speech_recognition' has no attribute 'Recognizer'</code>,
    ensure that no file named <code>speech_recognition.py</code> exists in your project directory.
  </li>
  <li>
    <strong>Wake-Up Command Not Recognized:</strong>  
    Check that your microphone is correctly configured, ambient noise is minimized, and that the wake-up word ("AI3") is defined in the command logic.
  </li>
  <li>
    <strong>Dependency Issues:</strong>  
    Confirm all required libraries are installed in your virtual environment.
  </li>
</ul>

<h2>Command Logic</h2>
<p>
  The application uses an external JSON file (<code>command_logic.json</code>) to define available commands and actions. The commands are organized by mode:
</p>
<h3>Monitor Mode</h3>
<ul>
  <li><strong>"ai3 submit prompt"</strong>: Submits the entered prompt (action: submit, message: "ai3 submitting prompt.", next mode: listening).</li>
  <li><strong>"ai3 close app"</strong>: Closes the application (action: close, message: "ai3 closing down.", next mode: exit).</li>
  <li><strong>"ai3 open gpt"</strong>: Opens ChatGPT in your browser (action: chat_gpt_command, message: "ai3 opening ChatGPT.", next mode: monitor).</li>
  <li><strong>"ai3 record message"</strong>: Starts recording (action: update_status, message: "ai3 recording.", next mode: listening).</li>
  <li><strong>"ai3 next voice"</strong>: Switches to the next voice (action: next_voice, message: "Switching to the next voice.", next mode: command).</li>
  <li><strong>"ai3 next model"</strong>: Switches to the next model (action: next_model, message: "Switching to the next model.", next mode: command).</li>
  <li><strong>"ai3 go to"</strong>: Enters browsing mode (action: go_to, message: "Switching to browsing mode.", next mode: browsing).</li>
</ul>
<h3>Listening Mode</h3>
<ul>
  <li><strong>"ai3 exit"</strong>: Exits listening mode and returns to monitor mode (action: update_status, message: "ai3 going to sleep.", next mode: monitor).</li>
  <li><strong>"ai3 submit prompt"</strong>: Submits the prompt (action: submit, message: "ai3 submitting prompt.", next mode: listening).</li>
</ul>
<h3>Command Mode</h3>
<ul>
  <li><strong>"ai3 submit prompt"</strong>: Submits the prompt (action: submit, message: "ai3 submitting prompt.", next mode: listening).</li>
  <li><strong>"ai3 exit"</strong>: Exits command mode and returns to monitor mode (action: exit, message: "ai3 going to sleep.", next mode: monitor).</li>
  <li><strong>"ai3 close"</strong>: Closes the application (action: close, message: "ai3 closing down.", next mode: exit).</li>
  <li><strong>"ai3 record"</strong>: Starts recording (action: update_status, message: "ai3 recording.", next mode: listening).</li>
  <li><strong>"ai3 next voice"</strong>: Switches to the next voice (action: next_voice, message: "Switching to the next voice.", next mode: command).</li>
  <li><strong>"ai3 next model"</strong>: Switches to the next model (action: next_model, message: "Switching to the next model.", next mode: command).</li>
</ul>
<h3>Browsing Mode</h3>
<ul>
  <li><strong>"ai3 exit"</strong>: Exits browsing mode and returns to monitor mode (action: update_status, message: "Exiting browsing mode.", next mode: monitor).</li>
</ul>

<h2>Conclusion</h2>
<p>
  The AI3 Voice-Controlled Application provides a comprehensive, hands-free interface for interacting with your computer. It integrates voice recognition, text-to-speech, web automation, and language model responses, all configured via a detailed command logic file. Follow the detailed instructions and dependency installations above to set up and use the system. For further customization, refer to the <code>command_logic.json</code> file and adjust the mappings as needed.
</p>

</body>
</html>
