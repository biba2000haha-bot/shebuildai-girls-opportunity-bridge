# G-O-B (Girls Opportunity Bridge)

**Bridging girls to a digital future.**

G-O-B helps schoolgirls in Kaduna, Nigeria, find and apply for real opportunities, through weekly circles led by Big Sisters and an AI buddy, Kaira, that speaks Hausa. Big Sisters are young women from the community who mentor the girls.

This is a She Builds AI Fellowship capstone project.

**[Try the live prototype](https://claude.ai/artifact/TCarXakwM6VQFVC6SxkLf5)**

![Learn, a lesson card and Scholarships on a phone](docs/images/screens-phone.png)

## The problem

School outreach gets girls interested in technology, and then it ends. Girls do not hear about opportunities, do not know what to learn next, cannot pay private ICT centre fees, and have nobody to follow up with them.

## Objectives

1. Teach basic digital and AI skills in Hausa and English.
2. Show each girl which scholarships and trainings fit her, and what she still needs.
3. Turn every missing requirement into her next lesson.
4. Prepare girls for computer-based exams such as JAMB.
5. Keep in touch with each girl for 12 months, so she takes a real next step.

The first pilot is planned for 20 SS3 girls at GGSS Maimuna Gwarzo, Kaduna, starting in February 2027.

## What the prototype does

| Feature | What it does |
|---|---|
| Learn | 21 short lessons with pictures, quizzes and small tasks |
| Listen | Recorded Hausa voice for every lesson card |
| Practice CBT | A timed 10-question computer test (practice only, not JAMB software) |
| Scholarships | Scores scholarships and trainings against a girl's details and shows her gaps |
| Ask Kaira | An AI study buddy that stays on learning topics |
| Big Sister pages | Add girls, take attendance, see who needs a check-in |

The scholarships and trainings are real: nine government, NGO and company programmes, each checked against its official website or announcement on 27 December 2026. Closing dates change, so they need a fresh check before the pilot starts.

## Run it on your computer

You need Python 3 or any simple web server. There is nothing to install or build.

```
cd frontend
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

Lessons, quizzes, practice CBT, Scholarships and the Big Sister pages work this way, with made-up sample names. Ask Kaira needs the [live prototype](https://claude.ai/artifact/TCarXakwM6VQFVC6SxkLf5), because the AI runs through Claude there.

## What is in this repository

```
frontend/            The responsive website (HTML, CSS and JavaScript)
  index.html         Pages, menu, lessons, matching and styles
  pics.js, pics.css  Lesson pictures and captions
  img/               Picture files
  audio/             Hausa lesson recordings
docs/
  1-product-concept.pdf
  2-product-requirements.pdf
  3-user-workflow.pdf
  4-ui-ux-design.pdf
  user-workflow.md   The flow diagrams, readable on GitHub
  images/            Diagrams and screenshots
```

## Team

| Name | Role |
|---|---|
| Habibat Abdulkareem | Project Team Lead |
| Precious Nuhu | Project Team Member |
| Alamin Musa Magaga | She Builds AI facilitator |

## Privacy

Most users are under 18. Never add a real girl's name, answers, photo or contact details to this repository. All names in the prototype are made up.

## Next steps

- Server with FastAPI and a database, and a simple login for Big Sisters
- 10 to 15 real, checked opportunities
- Automatic safety alert from Kaira to a Big Sister
- Hausa review by a teacher, and testing with girls

## Credits

- Hausa lesson voice: [Murya](https://huggingface.co/adab-tech/murya-piper-hausa-tts), Adamu Danjuma Abubakar, CC BY-NC-SA 4.0 (non-commercial use only)
- Lesson pictures: Fluent Emoji by Microsoft (MIT) and Simple Icons (CC0)
- Keyboard photo: [Rosenfeld Media](https://www.flickr.com/photos/rosenfeldmedia/3261620660), CC BY 2.0
- Mouse photo: [Emilian Robert Vicol](https://www.flickr.com/photos/free-stock/4817557344), CC BY 2.0
