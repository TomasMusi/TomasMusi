<!-- Header -->
<p align="center">
  <a href="https://tomasmusi.github.io/en/">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3200&pause=900&color=FF6A2B&center=true&vCenter=true&width=640&lines=Full-stack+developer+%40+HAVEL+%26+PARTNERS;Building+AI+agents+for+legal+workflows;C%23+%2F+.NET+%C2%B7+React+%C2%B7+TypeScript;Embedded+systems+%C2%B7+Arduino+%C2%B7+LoRa;Rakathon+2026+finalist" alt="Typing intro" />
  </a>
</p>

<p align="center">
  <a href="https://tomasmusi.github.io/en/"><img src="https://img.shields.io/badge/Portfolio-tomasmusi.github.io-ff6a2b?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=0c0d0b" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/tom%C3%A1%C5%A1-musil-82755537b/"><img src="https://img.shields.io/badge/LinkedIn-Tom%C3%A1%C5%A1%20Musil-7fd6c2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0c0d0b" alt="LinkedIn" /></a>
  <a href="mailto:tomas.musilmt@gmail.com"><img src="https://img.shields.io/badge/Email-tomas.musilmt%40gmail.com-ff4f5e?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0c0d0b" alt="Email" /></a>
  <a href="https://tomasmusi.github.io/Tomas_Musil_CV.pdf"><img src="https://img.shields.io/badge/Download-CV-eceae2?style=for-the-badge&logo=readdotcv&logoColor=0c0d0b&labelColor=ff6a2b" alt="Download CV" /></a>
</p>

<p align="center">
  <b>Currently:</b> Working For <b>HAVEL & PARTNERS</b>
  <br />
  <sub>Brno, Czech Republic · Open to new projects</sub>
</p>

<br />

## `> whoami`

IT high school student with hands-on experience as a **full-stack developer**, working mainly with **C#/.NET, React and TypeScript**. C# is my favourite.

Outside of the web I'm into **embedded systems**, desktop apps and **ML/AI** — most of my free time goes into projects with Arduino and Raspberry Pi.

<br clear="right" />

---

## Tech stack

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=cs,dotnet,c,cpp,ts,py,react&theme=dark&perline=7" alt="Languages & frameworks" />
    <br />
    <img src="https://skillicons.dev/icons?i=mysql,postgres,git,docker,linux,azure,githubactions,arduino,raspberrypi&theme=dark&perline=9" alt="Databases, tools & hardware" />
  </a>
</p>

<div align="center">

| | |
| :-- | :-- |
| **Languages** | `C#` `C` `C++` `TypeScript` `Python` |
| **Frameworks** | `.NET` `Entity Framework` `React` `React Native` |
| **Databases** | `MySQL` `PostgreSQL` |
| **Tools** | `Git` `Docker` `Linux` `CI/CD` `SSMS` `Azure` |
| **Hardware** | `Arduino` `Raspberry Pi` `LoRa` |

</div>

---

## Work experience

> ### Full-Stack Developer · **HAVEL & PARTNERS**
> `Oct 2025 – Present` · Part-time · hybrid &nbsp;![current](https://img.shields.io/badge/current-ff6a2b?style=flat-square)
>
> - Building **AI agents**.
> - Developing frontend and backend of the firm's internal legal software, used by lawyers across the entire firm.
>
> ![C#](https://img.shields.io/badge/C%23-1b1e19?style=flat-square) ![Python](https://img.shields.io/badge/Python-1b1e19?style=flat-square) ![React](https://img.shields.io/badge/React-1b1e19?style=flat-square) ![MySQL](https://img.shields.io/badge/MySQL-1b1e19?style=flat-square) ![Azure](https://img.shields.io/badge/Azure-1b1e19?style=flat-square)

> ### Full-Stack Developer · **eSports.cz**
> `Sep 2025 – Feb 2026` · Contract
>
> - Developed the backend for **Chance Liga Fantasy**.
> - Built smaller web applications for various sports teams.
>
> ![C#](https://img.shields.io/badge/C%23-1b1e19?style=flat-square) ![TypeScript](https://img.shields.io/badge/TypeScript-1b1e19?style=flat-square) ![React](https://img.shields.io/badge/React-1b1e19?style=flat-square) ![Git](https://img.shields.io/badge/Git-1b1e19?style=flat-square)

> ### Backend Developer · **StanekTech**
> `Jan 2025 – Oct 2025` · Contract · remote
>
> - Developed web and mobile applications and e-commerce stores for clients.
> - Example: **React Native** mobile app and website for the energy company **Electree**.
>
> ![C#](https://img.shields.io/badge/C%23-1b1e19?style=flat-square) ![TypeScript](https://img.shields.io/badge/TypeScript-1b1e19?style=flat-square) ![React](https://img.shields.io/badge/React-1b1e19?style=flat-square) ![React Native](https://img.shields.io/badge/React%20Native-1b1e19?style=flat-square)

---

## Projects

### MIRA
<sub>**Hack jak Brno 2026 · healthcare** · 27–29 Nov 2026</sub>

<p align="center">
  <img src="https://tomasmusi.github.io/media/mira.webp" alt="MIRA — the MRI radiographer's companion (poster in Czech)" width="88%" />
</p>

Wrong parameters or a corrupted image are often discovered only when the radiologist reads the scan — when the patient is already home. **MIRA** is a DICOM network node between the MRI scanner and PACS that checks every **prostate MRI** series within seconds and reports problems to the radiographer **while the patient is still in the scanner**.

<details>
<summary><b>How it works</b></summary>
<br />

| # | Step | What happens |
| :-: | :-- | :-- |
| 1 | **Receive** | The scanner sends images over DICOM (C-STORE). MIRA keeps them in memory only and never writes them to disk. |
| 2 | **Parameter check** | DICOM tags are checked against the institute's protocol (PI-RADS / PI-QUAL): slice thickness, resolution, FOV, TE/TR, b-values and more. |
| 3 | **Image analysis** | Looks for 7 artefact types in the prostate region: motion, noise, spike, zipper, metal, aliasing and slab discontinuity. |
| 4 | **Verdict** | The radiographer sees a colour status, the image with the problem marked and advice on what to do. |
| 5 | **Send to PACS** | Clean series go to PACS automatically; faulty ones are held and can be approved manually. A PI-QUAL v2 score and a PDF report complete the exam. |

**Results:** on 25 real exams from Masaryk Memorial Cancer Institute, the exam verdict is correct in 100% of cases and the series verdict in 91%; motion is caught in 84% with 9% false alarms. On 153 test exams with simulated faults, accuracy is 100%.

**Privacy by design:** no neural network or LLM at runtime and the data never leaves the hospital. Results are stored without patient name or ID as FHIR R4 Observations in InterSystems IRIS for Health.

</details>

![Python](https://img.shields.io/badge/Python-1b1e19?style=flat-square&logo=python&logoColor=ff4f5e) ![FastAPI](https://img.shields.io/badge/FastAPI-1b1e19?style=flat-square&logo=fastapi&logoColor=ff4f5e) ![pydicom](https://img.shields.io/badge/pydicom-1b1e19?style=flat-square) ![NumPy](https://img.shields.io/badge/NumPy-1b1e19?style=flat-square&logo=numpy&logoColor=ff4f5e) ![SciPy](https://img.shields.io/badge/SciPy-1b1e19?style=flat-square&logo=scipy&logoColor=ff4f5e) ![React](https://img.shields.io/badge/React-1b1e19?style=flat-square&logo=react&logoColor=ff4f5e) ![Electron](https://img.shields.io/badge/Electron-1b1e19?style=flat-square&logo=electron&logoColor=ff4f5e) ![SQLite](https://img.shields.io/badge/SQLite-1b1e19?style=flat-square&logo=sqlite&logoColor=ff4f5e) ![FHIR R4](https://img.shields.io/badge/FHIR%20R4-1b1e19?style=flat-square)

<br />

### Pill sken
<sub>**Rakathon 2026 · AI in healthcare** · 2026</sub>

<p align="center">
  <img src="https://tomasmusi.github.io/media/pillsken.webp" alt="Pill sken — the mobile app and the doctor's view" width="88%" />
</p>

Patients — especially oncology patients — often take many medicines from different doctors and can't recall exact names or dosages at the appointment. **Pill sken** uses AI to turn a photo of a medicine box or a handwritten note into a structured medication list the patient hands to their doctor, who gets a sortable table with checks for **interactions**, **relation to oncology treatment** and **duplicate active substances**.

<details>
<summary><b>How it works</b></summary>
<br />

| # | Step | What happens |
| :-: | :-- | :-- |
| 1 | **Scan** | The patient snaps the box or a handwritten note. AI extracts the name, strength, dosage and active substance. |
| 2 | **Review** | The patient reviews and corrects the data, then saves it to a personal medicine library. |
| 3 | **Manual entry** | No box at hand? Type it in — the app checks the entry against a drug database and flags mistakes. |
| 4 | **Library** | Browse, search, sort and filter medicines by name, dosage and more. |
| 5 | **Share with doctor** | The patient picks medicines and generates a QR code with a PIN valid for one minute. The doctor scans it or enters the PIN. |

**Privacy by design:** anonymous account (nickname only), data shared only in person with a short-lived code, and deleted from the servers after the session.

</details>

<br />

### YSpace · CIMER
<sub>**Student satellite · FEKT VUT** · 2025 – 2026 · 5 months</sub>

Research and development of satellite technology at the Faculty of Electrical Engineering and Communication, Brno University of Technology.

- Programmed **communication protocols** for the satellite's firmware.
- Took part in the project's design challenges and worked with the team on solutions for satellite research.

> [!TIP]
> **CIMER was selected for ESA *Fly Your Satellite! Design Booster*** — with ESA mentoring, workshops and test facilities.

![C](https://img.shields.io/badge/C-1b1e19?style=flat-square&logo=c&logoColor=7fd6c2) ![C++](https://img.shields.io/badge/C%2B%2B-1b1e19?style=flat-square&logo=cplusplus&logoColor=7fd6c2) ![LoRa](https://img.shields.io/badge/LoRa-1b1e19?style=flat-square&logo=lora&logoColor=7fd6c2) ![Firmware](https://img.shields.io/badge/Firmware-1b1e19?style=flat-square&logo=espressif&logoColor=7fd6c2)

<br />

### Lineárium
<sub>**Past project · former team lead** · 2025</sub>

Our Hackathon 2025 prototype turned into a game that teaches **mathematical functions** in schools.

- **Led the engineering team** — coordinated frontend and backend, split the work and owned the technical architecture.
- Worked closely with the **creative director of Bohemia Interactive** on the visual and UX direction of the game.

![React](https://img.shields.io/badge/React-1b1e19?style=flat-square&logo=react&logoColor=ff6a2b) ![TypeScript](https://img.shields.io/badge/TypeScript-1b1e19?style=flat-square&logo=typescript&logoColor=ff6a2b) ![C#](https://img.shields.io/badge/C%23-1b1e19?style=flat-square&logo=dotnet&logoColor=ff6a2b) ![.NET](https://img.shields.io/badge/.NET-1b1e19?style=flat-square&logo=dotnet&logoColor=ff6a2b)

---

## Hackathons & competitions

#### Hack jak Brno 2026

A healthcare hackathon at **St. Anne's University Hospital in Brno**, 27–29 November. As team **404 Founders** we took on the MR.buddy challenge and built a working system in one weekend (→ **MIRA**).

<sub>Team: Davyd Steslavskyi</sub>

#### Rakathon 2026 — Finalist, Prague

Our team made it all the way to the **final in Prague** with an app for the PillGaze challenge (→ **Pill sken**). In very little time we had to digest the brief, design a solution, split roles and turn it into a working prototype — working alongside doctors and IT experts. The final was also attended by the **Prime Minister and the Minister of Health**.

<sub>Team: Davyd Steslavskyi · Jiří Pölzer · Tobiáš Trkan</sub>

#### Junior HackAthon 2025

A great experience full of inspiration, intense learning and teamwork — and a chance to push our skills to the next level.

<sub>Team: Tomáš Adam · Davyd Steslavskyi</sub>

#### Also took part in

**Samsung Solve for Tomorrow** 2026 · **AT&T Hackathon Junior** 2025 · **ExxonMobil** 2025

<br />

<p align="center">
  <img src="https://tomasmusi.github.io/media/pitch-2-sm.webp" alt="Pitching our solution to the jury" width="32%" />
  <img src="https://tomasmusi.github.io/media/finalists-sm.webp" alt="Teams on stage" width="32%" />
  <img src="https://tomasmusi.github.io/media/att-team-sm.webp" alt="AT&T Hackathon Junior 2025 — watching the pitches" width="32%" />
</p>
<p align="center"><sub><i>Behind the scenes — Rakathon 2026 · AT&T Hackathon 2025</i></sub></p>

---

## Education

**Information Technology** — EDUCAnet Brno, Secondary Vocational School
<br /><sub>`Sep 2023 – Present`</sub>

## Off the keyboard

I train **wrestling** and **Brazilian Jiu-Jitsu (BJJ)**.

---

<h3 align="center">Let's build something</h3>
<p align="center">Looking for a backend, full-stack or hardware-minded developer? Say hi.</p>

<p align="center">
  <a href="mailto:tomas.musilmt@gmail.com"><img src="https://img.shields.io/badge/Get%20in%20touch-ff6a2b?style=for-the-badge&logo=gmail&logoColor=160a04" alt="Get in touch" /></a>
  <a href="https://tomasmusi.github.io/en/"><img src="https://img.shields.io/badge/Visit%20portfolio-0c0d0b?style=for-the-badge&logo=googlechrome&logoColor=ff6a2b" alt="Visit portfolio" /></a>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:ff6a2b,45:1b1e19,100:0c0d0b&height=120&section=footer" alt="" width="100%" />
