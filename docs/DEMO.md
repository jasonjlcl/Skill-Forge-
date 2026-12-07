# Two-minute demo

Start Skill Forge using the [local development guide](CONFIGURATION.md) and sign in with a disposable local profile. These screenshots show the local application with in-memory storage and deterministic fallback responses. The chat capture uses a synthetic Quality Control note seeded into the in-memory vector store through the application factory. The quiz and analytics captures use a separate disposable profile run without indexed notes. To reproduce a source-panel example from the standard setup, use [ChromaDB and the ingestion command](CONFIGURATION.md#run-with-postgresql-and-chromadb) with your own sample training note.

| Time | Show | Explain |
| --- | --- | --- |
| 0:00–0:20 | Open the workspace as a beginner and select **Quality Control**. | “A new operator can pick the module they need and get an explanation at their experience level.” |
| 0:20–0:55 | Ask “How does a supervised Quality Control training session begin?” Open **View Sources**. | “The app looks up relevant training material and shows the passage it found. The local answer uses deterministic fallback. If you skip document ingestion, the panel shows that no sources were retrieved.” |
| 0:55–1:25 | Select **Quiz**, start a quiz, submit an answer and show the immediate feedback. | “The learner can practice the module, see feedback and complete the remaining questions. This demo uses the built-in quiz path.” |
| 1:25–1:50 | Complete the quiz and open **Stats**. For a recording, cut ahead to the completed quiz to stay within time. | “The employee can see module progress, recent scores and time on task.” |
| 1:50–2:00 | Return to the [evaluation evidence](EVALUATION.md). | “The retrieval fixture returned the expected first source in all four cases. It’s a regression check for the software.” |

## Local screenshots

**Training chat and source panel**

![Skill Forge Quality Control chat in local fallback mode](screenshots/training-chat.jpg)

**Quiz feedback**

![Skill Forge scored answer and feedback for the first quiz question](screenshots/quiz-feedback.jpg)

**Learner analytics**

![Skill Forge analytics showing Quality Control progress and a completed demo quiz](screenshots/learner-analytics.jpg)
