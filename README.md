# 🤖 JARVIS – Personal Web Assistant

<p align="center">
  <strong>A smart, voice-enabled personal web assistant with an interactive command centre.</strong>
</p>

<p align="center">
  <a href="https://jarvis-x-iota.vercel.app/">
    <img src="https://img.shields.io/badge/Live_Demo-Visit_JARVIS-00D9F5?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black">
  <img src="https://img.shields.io/badge/Deployment-Vercel-black?style=flat&logo=vercel">
  <img src="https://img.shields.io/badge/Status-Active-success?style=flat">
</p>

---

## 📌 Overview

JARVIS is a browser-based personal assistant developed to bring everyday digital utilities into one interactive workspace.

Inspired by the concept of intelligent virtual assistants, JARVIS combines voice interaction, information retrieval, weather updates, news feeds, web search, and personal productivity tools through a modern dashboard.

The project explores frontend development, JavaScript-based functionality, API integration, browser speech technologies, and interactive user interface design.

**Live Application:** https://jarvis-x-iota.vercel.app/

## ✨ Key Features

| Feature | Description |
|---|---|
| 🎙️ Voice Interaction | Voice input and browser-based speech output |
| 💬 Assistant Interface | Interactive chat-style command interface |
| 🌤️ Live Weather | Current weather conditions and daily forecasts using Open-Meteo |
| 📰 Live News | News headlines retrieved from public RSS feeds |
| 🔎 Web Search | Quick access to Google search through the assistant |
| 📝 Notes | Create and manage personal notes |
| ✅ Task Management | Add, track, and manage everyday tasks |
| 🕒 Dashboard | Personal command centre with local time and activity overview |
| 🌗 Theme Support | Dark and light interface options |
| 🌐 Multilingual Interaction | Demonstrates Hindi and English text interaction |

## 🖥️ Screenshots

### 1. Main Dashboard

The central workspace provides access to the assistant, weather, news, web search, notes, and tasks.

![JARVIS Dashboard](docs/screenshots/dashboard.png)

### 2. Voice Assistant Interface

Interactive chat interface with voice input, text commands, and speech output.

![JARVIS Assistant](docs/screenshots/assistant.png)

### 3. Live Weather

Displays weather conditions, temperature, humidity, wind speed, and forecast information.

![JARVIS Weather](docs/screenshots/weather.png)

### 4. Live News

Displays recent headlines through publicly available RSS feeds.

![JARVIS News](docs/screenshots/news.png)

### 5. Notes and Task Management

A simple productivity section for storing notes and managing daily tasks.

![JARVIS Notes and Tasks](docs/screenshots/notes-tasks.png)

### 6. Assistant Responses

Demonstrates the assistant's text-based question and response interface.

![JARVIS Chat Responses](docs/screenshots/chat-responses.png)

## 🛠️ Technologies Used

**Frontend**
- HTML5 – Application structure
- CSS3 – Styling, layout, animations, and responsive interface
- JavaScript – Application logic and interactive functionality

**APIs and Browser Technologies**
- Open-Meteo API – Weather information and forecasts
- RSS2JSON – Public RSS feed integration
- Web Speech API – Browser-supported speech recognition
- SpeechSynthesis API – Text-to-speech output
- Browser Local Storage – Local notes and task persistence

**Deployment**
- GitHub – Source code management
- Vercel – Application deployment

## ⚙️ Getting Started

You can run JARVIS locally on your computer.

### Prerequisites

- A modern web browser (Chrome or Edge recommended)
- Internet connection
- Git (optional, for cloning the repository)

### Installation

**1. Clone the repository**

```bash
git clone YOUR_REPOSITORY_URL
```

**2. Navigate to the project directory**

```bash
cd JARVIS
```

**3. Open the application**

Open `index.html` in your browser.

Alternatively, use the VS Code Live Server extension.

**4. Allow microphone permissions**

Allow microphone access when prompted to use voice input.

## 💡 Example Interactions

Some examples of interactions demonstrated by JARVIS:

- Ask questions about general topics.
- Ask questions in Hindi or English.
- Request weather information.
- Load technology news headlines.
- Search for courses online.
- Use voice input to interact with the assistant.
- Save personal notes.
- Add and manage daily tasks.

## ⚠️ Limitations and Considerations

JARVIS is an academic web development project and has some technical limitations:

1. **Browser Compatibility:** Voice recognition availability and performance depend on browser support and microphone permissions.

2. **Internet Dependency:** Weather information, news feeds, and web search require an active internet connection.

3. **External Services:** Weather and news functionality depend on Open-Meteo and third-party RSS feed services. Their availability is not guaranteed.

4. **Local Storage:** Notes and tasks are stored in the current browser. They are not automatically synchronised across devices or browsers and may be lost if browser data is cleared.

5. **Voice Output:** Speech synthesis depends on the voices available in the user's operating system and browser.

6. **No Dedicated Backend:** The current application does not provide a dedicated server, user authentication, or cloud database.

7. **AI Integration:** The current implementation does not depend on a dedicated external LLM API. Assistant responses and supported interactions should be understood within the capabilities of the implemented application.

## 🔮 Future Enhancements

- Integration with an AI language model for more advanced conversational responses.
- Improved multilingual voice recognition and speech output.
- Cloud-based storage for notes and tasks.
- User authentication and personalised settings.
- Additional productivity tools and external API integrations.
- Improved error handling and browser compatibility.

## 👨‍💻 Development and Contributions

JARVIS was developed as a collaborative academic project by a team of four members at **HRIT University, Ghaziabad, Uttar Pradesh**.

### My Role – Nishant Singh
**Project Lead & Primary Developer**

- Led the overall project development.
- Implemented the core application logic and frontend functionality.
- Worked on API integrations and interactive features.
- Developed the assistant interface and voice interaction functionality.
- Worked on the dashboard, UI design, and productivity features.
- Managed project development and integration.

### Team Contributions

- **Project Ideation:** Initial concept and project idea.
- **Voice Technology Research:** Research and references for voice input and output functionality.
- **Project Development:** Collaborative academic project work.

*Individual team member names and contributions should be added and verified before publication.*

## 🎓 Project Information

| Detail | Information |
|---|---|
| Project Name | JARVIS |
| Project Type | Academic Team Project |
| Institution | HRIT University |
| Domain | Web Development |
| Development Approach | Frontend and API Integration |
| Deployment | Vercel |

## 📄 License

This project was developed for academic and educational purposes.

Unless a specific open-source license is added to this repository, all rights remain with the respective copyright holders.

---

<p align="center">
  <strong>JARVIS – Your Workspace. Your Commands. Your Assistant.</strong>
</p>

<p align="center">
  Built with dedication by the JARVIS project team.
</p>
