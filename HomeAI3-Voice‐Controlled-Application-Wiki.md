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
  The AI3 application is a Python-based voice-controlled system that uses speech recognition and text-to-speech to interact with users via voice commands. It features a Tkinter graphical interface, integrates natural language processing and web automation, and uses a pre-trained language model (GPT-Neo) to generate responses. The application listens for specific voice commands (e.g., saying "AI3") and executes actions such as browsing to a URL, submitting prompts to a language model, or switching voices/models.
</p>

<h2>Key Features</h2>
<ul>
  <li><strong>Voice Wake-Up and Command Recognition:</strong> Starts in a “sleeping” state until the wake-up command is spoken.</li>
  <li><strong>Text-to-Speech:</strong> Uses pyttsx3 to convert text messages into spoken words for auditory feedback.</li>
  <li><strong>Speech Recognition:</strong> Employs the SpeechRecognition library to capture and interpret voice commands.</li>
  <li><strong>Graphical User Interface:</strong> Built with Tkinter to display status messages, prompt input, response output, and logs.</li>
  <li><strong>Web Automation and Response Generation:</strong> Uses Playwright for web browsing actions and Hugging Face Transformers (GPT-Neo) for generating responses.</li>
  <li><strong>Dynamic Command Handling:</strong> Loads command logic from an external JSON file (<code>command_logic.json</code>) that maps specific voice commands to actions.</li>
</ul>

<h2>Architecture & Components</h2>
<ol>
  <li>
    <strong>Voice Processing and TTS:</strong>
    <ul>
      <li><code>SpeechRecognition</code> captures audio from the microphone and converts it to text via Google's API.</li>
      <li><code>pyttsx3</code> converts text messages into audible speech for feedback.</li>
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
      <li>This allows for flexible, dynamic mapping of spoken phrases to application behaviors.</li>
    </ul>
  </li>
  <li>
    <strong>Response Generation and Web Automation:</strong>
    <ul>
      <li>Loads a pre-trained language model (GPT-Neo) and its tokenizer to generate responses from prompts.</li>
      <li>Utilizes Playwright and Python’s <code>webbrowser</code> module to automate web navigation based on commands.</li>
    </ul>
  </li>
</ol>

<h2>User Guide</h2>
<p>
  This section provides detailed instructions on how to set up and use the AI3 application.
</p>

<h3>Pre-requisites</h3>
<ul>
  <li>Ensure your computer’s microphone is properly connected and configured.</li>
  <li>Install all required dependencies, such as SpeechRecognition, pyttsx3, transformers, playwright, etc.</li>
  <li>Make sure there is no local file named <code>speech_recognition.py</code> in your project to avoid import conflicts.</li>
</ul>

<h3>Launching the Application</h3>
<ol>
  <li>Open a terminal or your preferred Python IDE.</li>
  <li>Activate your virtual environment if not already active.</li>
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
      <li>Speak the wake-up word <strong>"AI3"</strong> clearly into your microphone. This changes the system from the “monitor” state to an active state ready to receive further commands.</li>
    </ul>
  </li>
  <li>
    <strong>Submitting a Prompt:</strong>
    <ul>
      <li>In either "monitor", "listening", or "command" mode, say <strong>"ai3 submit prompt"</strong> to capture the prompt entered in the text area and process it.</li>
      <li>The system will then generate a response using the language model and display it in the response area, while also speaking the response aloud.</li>
    </ul>
  </li>
  <li>
    <strong>Switching Voices and Models:</strong>
    <ul>
      <li>Say <strong>"ai3 next voice"</strong> to cycle through the available text-to-speech voices.</li>
      <li>Say <strong>"ai3 next model"</strong> to switch between different language models (e.g., GPT-Neo variants).</li>
    </ul>
  </li>
  <li>
    <strong>Browsing Mode:</strong>
    <ul>
      <li>Say <strong>"ai3 go to"</strong> to initiate browsing mode. The system will listen for a website name and then navigate to the constructed URL (e.g., "ai3 go to wikipedia" opens "https://www.wikipedia").</li>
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
      <li>Say <strong>"ai3 record message"</strong> (or "ai3 record") to begin recording a message; this typically updates the status and transitions the system into a listening state.</li>
    </ul>
  </li>
  <li>
    <strong>Closing the Application:</strong>
    <ul>
      <li>Say <strong>"ai3 close app"</strong> (or "ai3 close") to terminate the application.</li>
    </ul>
  </li>
</ol>

<h2>Detailed Command Manual</h2>
<p>
  The following commands are defined in the <code>command_logic.json</code> file. They are organized by mode and include the specific actions, messages, and state transitions.
</p>

<h3>Monitor Mode</h3>
<ul>
  <li><strong>"ai3 submit prompt"</strong>
    <ul>
      <li>Action: <em>submit</em></li>
      <li>Message: <em>"ai3 submitting prompt."</em></li>
      <li>Next Mode: <em>listening</em></li>
    </ul>
  </li>
  <li><strong>"ai3 close app"</strong>
    <ul>
      <li>Action: <em>close</em></li>
      <li>Message: <em>"ai3 closing down."</em></li>
      <li>Next Mode: (terminates the application)</li>
    </ul>
  </li>
  <li><strong>"ai3 open gpt"</strong>
    <ul>
      <li>Action: <em>chat_gpt_command</em></li>
      <li>Message: <em>"ai3 opening ChatGPT."</em></li>
      <li>Next Mode: <em>monitor</em></li>
    </ul>
  </li>
  <li><strong>"ai3 record message"</strong>
    <ul>
      <li>Action: <em>update_status</em></li>
      <li>Message: <em>"ai3 recording."</em></li>
      <li>Next Mode: <em>listening</em></li>
    </ul>
  </li>
  <li><strong>"ai3 next voice"</strong>
    <ul>
      <li>Action: <em>next_voice</em></li>
      <li>Message: <em>"Switching to the next voice."</em></li>
      <li>Next Mode: <em>command</em></li>
    </ul>
  </li>
  <li><strong>"ai3 next model"</strong>
    <ul>
      <li>Action: <em>next_model</em></li>
      <li>Message: <em>"Switching to the next model."</em></li>
      <li>Next Mode: <em>command</em></li>
    </ul>
  </li>
  <li><strong>"ai3 go to"</strong>
    <ul>
      <li>Action: <em>go_to</em></li>
      <li>Message: <em>"Switching to browsing mode."</em></li>
      <li>Next Mode: <em>browsing</em></li>
    </ul>
  </li>
</ul>

<h3>Listening Mode</h3>
<ul>
  <li><strong>"ai3 exit"</strong>
    <ul>
      <li>Action: <em>update_status</em></li>
      <li>Message: <em>"ai3 going to sleep."</em></li>
      <li>Next Mode: <em>monitor</em></li>
    </ul>
  </li>
  <li><strong>"ai3 submit prompt"</strong>
    <ul>
      <li>Action: <em>submit</em></li>
      <li>Message: <em>"ai3 submitting prompt."</em></li>
      <li>Next Mode: <em>listening</em></li>
    </ul>
  </li>
</ul>

<h3>Command Mode</h3>
<ul>
  <li><strong>"ai3 submit prompt"</strong>
    <ul>
      <li>Action: <em>submit</em></li>
      <li>Message: <em>"ai3 submitting prompt."</em></li>
      <li>Next Mode: <em>listening</em></li>
    </ul>
  </li>
  <li><strong>"ai3 exit"</strong>
    <ul>
      <li>Action: <em>exit</em></li>
      <li>Message: <em>"ai3 going to sleep."</em></li>
      <li>Next Mode: <em>monitor</em></li>
    </ul>
  </li>
  <li><strong>"ai3 close"</strong>
    <ul>
      <li>Action: <em>close</em></li>
      <li>Message: <em>"ai3 closing down."</em></li>
      <li>Next Mode: (terminates the application)</li>
    </ul>
  </li>
  <li><strong>"ai3 record"</strong>
    <ul>
      <li>Action: <em>update_status</em></li>
      <li>Message: <em>"ai3 recording."</em></li>
      <li>Next Mode: <em>listening</em></li>
    </ul>
  </li>
  <li><strong>"ai3 next voice"</strong>
    <ul>
      <li>Action: <em>next_voice</em></li>
      <li>Message: <em>"Switching to the
