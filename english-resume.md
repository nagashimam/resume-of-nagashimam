# Career Summary

As a front-end engineer with 5 years of experience, I am engaged in development using Angular. I led an in-house accessibility improvement project, leading the formulation of guidelines and knowledge sharing. Leveraging my skills in collaboration and cross-cultural communication gained from my international university education, TOEIC score of 920, and overseas study and work experience, I contribute to improving the quality of in-house development through my contributions to OSS and by actively gathering information on global technology trends.

## 5 Years of Practical Development Experience with Angular

After leaving a staffing company, I joined a financial systems company in January 2020. I was initially in charge of PC kitting and setting up in-house network devices before transitioning to front-end duties around June 2020. In addition to developing new feature screens, I was responsible for UI componentization and introducing Storybook and visual regression testing. I contributed to improving team code quality through internal guidelines, static analysis tool adoption, code reviews, and creating skill-check and training materials for junior engineers based on my experience as a Japanese language teacher.

In a new project that started in 2024, I collaborated with other team leaders on front-end architecture design and PoC, contributing to improvements in test coverage, bug rates, and execution speed. Specifically, for execution speed, I proposed dividing tests into small tests that run without a browser and medium tests that require a browser, reducing a test run that previously took over ten minutes to just a few minutes.

### Reference Links

- [AngularアプリでHTMLバリデーターを使いたい(Japanese only)](https://github.com/nagashimam/Kofu)

## 3.5 Years Leading In-House Accessibility Improvement Projects

Since around the summer of 2021, I have been responsible for planning and conducting study sessions and raising awareness for accessibility improvements. I collaborated with designers to plan and execute accessibility diagnostics with visually impaired individuals and conducted user interviews and usability tests with fully blind customers. Since around 2024, I have collaborated with the design, marketing, and public relations groups to expand these internal efforts, including group readings of the Digital Agency's web accessibility introduction guide and conducting user surveys targeting the elderly. In the new project that started in 2024, no special consideration for accessibility was initially given in the design and coding, but thanks to the increased awareness of accessibility within the company, it was evaluated by visually impaired individuals as being largely usable without major issues.

### Reference Links

- [アプリのアクセシビリティを改善しています(Japanese only)](https://note.minna-no-ginko.com/n/n84637dd5b03a)
- [アプリのアクセシビリティ改善で行っていること(Japanese only)](https://qiita.com/m-nagashima-zdf/items/eae175ca0b21828b40b4)

## Leveraging English Skills and Multicultural Collaboration to Gather Information and Contribute to OSS

I graduated from the Faculty of International Liberal Arts at Akita International University, where almost all classes were conducted in English. During my time there, I studied abroad in the U.S for two semesters (eight months), earning credits while engaging in group work and discussions with local and international students from around the world. After graduating in July 2014, I worked as a Japanese language teacher in Vietnam, returning in 2017 after my term was completed. I achieved a TOEIC score of 920 in March 2018. Leveraging my English proficiency and experience collaborating with people from diverse backgrounds, I have been translating English documents and committing to OSS.

### Reference Links

- [Angular向けStorybookのチュートリアルを日本語訳しました(Japanese only)](https://zenn.dev/nagashima/articles/c49c1f43209dc3)
- [bug: ion-router-outlet not marked aria-hidden when multiple overlays are presented and some dismissed](https://github.com/ionic-team/ionic-framework/issues/28180)
- [bug: unintended re-focus to input after selecting clear input button with iOS VoiceOver](https://github.com/ionic-team/ionic-framework/issues/29358)

---

## Applicable Skills &amp; Experience

- **Ionic・Angular / 5+ years of professional experience**
  - Developing new app screens and modifying existing ones
- **Storybook Introduction and Maintenance / 3+ years of professional experience**
  - Introduction and maintenance for existing apps, Japanese translation of the Angular tutorial, Storybook bug fixes
- **Visual Regression Testing Introduction and Maintenance / 1+ years of professional experience**
  - Introduction and maintenance for existing apps, bug fixes for related libraries (reg-cli)
- **Android App / 1+ years of professional experience**
  - Basic screen creation and integration with other apps
- **SQL / 1+ years of professional experience**
  - Basic DB operations including CRUD processing
- **Multi-cultural Communication and Collaboration / 3 years of professional experience with Vietnamese Japanese language teachers and office staff**
  - I conducted group work with students from various countries during my study abroad period in the U.S. After being assigned as a Japanese language teacher in Vietnam, I continued to work smoothly while communicating with local Japanese language teachers and office staff.

---

## Work History

### Japanese Language School

- **Period**: October 2014 ~ October 2017
- **Business Description**: Providing beginner and intermediate Japanese language education with a focus on conversation and cultural education in Ho Chi Minh and Da Nang, Vietnam

### Engineer Staffing Company

- **Period**: November 2017 ~ September 2019
- **Business Description**: General human resources dispatch, contract work, and consulting services

### Financial Systems Company

- **Period**: January 2020 ~ Present
- **Business Description**: Integrates the design of financial services from planning and proposal to system development and data utilization. Currently, I am involved in the development and operation of a banking app.

#### Key Achievements at this Company

- **UI Componentization, Storybook, and Visual Regression Testing Introduction**
  - **Period**: September 2020 ~ February 2021
  - The existing app had a problem where almost all screens were written in global CSS. To improve reusability and ease of modification, I promoted UI componentization. I restructured the code so that changing the style of a component generally only required referencing a single SCSS file, a significant improvement from having to refer to hundreds of files.
  - Prior to the introduction of Storybook, engineers had to input test data into the database to display app screens. As the company approached its grand opening, engineer workload was strained, meaning designers could effectively only view screens during progress checks held every few weeks to a month. By introducing Storybook, designers could independently check app screens without needing engineer involvement, allowing the design, implementation, and review cycle to be completed in as little as one day to a week. The new problem of occasional screen degradation arose from the more frequent cycles, but it was solved by introducing visual regression testing.
  - Reference: [UI開発におけるStorybookの活用法って？(Japanese only)](https://note.minna-no-ginko.com/n/n7d612e8d95e5)

- **Design System Construction**
  - **Period**: April 2021
  - When using the componentized UI in commercial code, a communication problem arose with designers. To solve this, I launched a working group to build a design system as a common language between designers and front-end engineers (a different engineer took over after the launch in April 2021).

- **Promoting Accessibility Improvements**
  - **Period**: April 2021 ~ Present
  - As a bank, which is a public utility, accessibility is an indispensable element of quality. However, it was a low priority due to a lack of in-house experts and limited development resources. When I discovered accessibility issues in the UI components while building the design system, I began an initiative to improve accessibility.
  - **Planned and Conducted In-House Study Sessions**: From January to June 2022, I invited an external lecturer to hold a one-hour accessibility study session weekly. We reviewed the WCAG outline and identified and discussed ways to fix problems with the existing app. I also gave a summary of the study session to business-side managers, including the CEO and CIO, and secured their buy-in on future activities.
  - **Standardized Accessibility-Conscious Coding**: Since January 2023, the fixes discussed in the study sessions have been applied to the app's main scenarios as needed. To ensure that members who joined after June 2022 and did not participate in the study sessions could also make correct fixes, I standardized accessibility-conscious coding through the following four points:
    - Organizing patterned fixes into shared modules
    - Creating a document that summarizes how to use the above modules and other considerations for HTML markup
    - Creating custom Markuplint and ESLint rules to check if the considerations summarized in the document are being correctly applied
    - Code reviews for fixes related to these shared modules, guidelines, and static analysis
  - **Measured the Effects of the Improvements**: The study sessions only involved able-bodied participants, and the effectiveness of the proposed solutions for people with disabilities had not been verified. I therefore hired an external company to plan and execute a test where a visually impaired individual operated the app with a screen reader. The result confirmed that the app was largely operable with a screen reader, as per our proposed fixes. We also conducted user interviews and usability tests with customers who contacted customer support. The results were largely the same as the external test.
  - **External Communication about Improvements**: After the tests confirmed the effectiveness of our improvements, we communicated the changes to customers through our internal blog and public events. The note "Improving App Accessibility" has received 108 likes as of August 2025 and has greatly contributed to the company's branding.
    - [アプリのアクセシビリティを改善しています(Japanese only)](https://note.minna-no-ginko.com/n/n84637dd5b03a)
    - [視覚障害のあるお客さまにお話を聞きました［前編］アクセシビリティvol.2(Japanese only)](https://note.minna-no-ginko.com/n/n4c6ecf64807d)
    - [アプリのアクセシビリティを改善しています「画面が見えているかのようだった」──視覚障害者へのユーザー調査で、私たちが“思い込み”に気づかされた話。［中編］　アクセシビリティvol.3(Japanese only)](https://note.minna-no-ginko.com/n/n4c6a40b111ba)
    - [「僕たちは、なにも知らなかった」視覚障害者との対話でデザイナーとエンジニアが得た、本当の“使いやすさ”［後編］　アクセシビリティvol.4(Japanese only)](https://note.minna-no-ginko.com/n/n5515bacc27e4)

- **Non-Functional Requirement Improvements**
  - **Period**: July 2024 ~ Present
  - Following my promotion to team leader, I took charge of improving non-functional requirements, including accessibility. As Angular and Ionic version upgrades were taking dozens of man-days, we decided to prioritize maintainability among the non-functional requirements. I brainstormed with team members to identify areas needing improvement and conducted a PoC for a solution. However, a fundamental improvement was difficult given the team's circumstances, so we are currently focusing on the following two points:
    1. Preventing low-maintainability code from being newly introduced into production
    2. Improving the development process to create time for fixing and reviewing non-functional requirements
  - **Preventing Low-Maintainability Code from Being Introduced into Production**: I identified that the bottleneck in quality and development efficiency, based on my 5 years of experience, lay in the knowledge and onboarding of team members, including partner companies. To help new members get up to speed smoothly, I created skill-check and training materials based on my experience as a Japanese language teacher. I also established a system to prevent low-quality code from being committed by organizing internal guidelines and static analysis tools.
  - **Improving the Development Process to Create Time for Fixing and Reviewing Non-Functional Requirements**: I conducted a survey on the development process for team members, which revealed that long review times for MRs were a development bottleneck. To reduce the time it takes for reviewers to understand changes, I had developers create a design document before starting to code and sync up with reviewers on the implementation policy, preventing rework and making it easier for reviewers to grasp the context of the code changes.

- **Community Management**
  - **Period**: February 2023 ~ Present
  - Jagu'e'r is a user group for companies using Google Cloud. It is divided into sub-groups by theme, such as security and data utilization, where participating companies exchange information. The Mobile/Smartphone App sub-group was launched in February 2023 as part of Jagu'e'r. I have been involved as a core member since the sub-group's inception, planning and executing meetups that are held every two months.

---

## Self-Promotion

My strengths as an engineer are the following two:

- The ability to proactively identify and solve problems and see them through to completion
- Leveraging English skills for information gathering and in-house knowledge sharing

### The Ability to Proactively Identify and Solve Problems and See Them Through to Completion

The first task I was assigned to when I was placed in my current department was to analyze existing source code. The analysis revealed that the code had a lot of duplication and that changes would have a large impact. I proposed UI componentization and the introduction of Storybook as a solution, but during the PoC, three issues arose:

1. There were no experts on Storybook in the company, so resources would be needed for them to get up to speed
2. There was a possibility that the design would break when replacing the existing UI with the componentized UI
3. As the number of screens covered by Storybook increased, it became difficult to find stories with broken layouts by sight

I solved issue 1 by translating the Storybook tutorial for Angular, and issues 2 and 3 by introducing visual regression testing.
Even while implementing the solutions, I encountered issues such as library bugs, but I overcame them by analyzing the library's source code to identify and fix the cause.

### Reference Links

- [Translating Storybook tutorial for Angular](https://github.com/chromaui/learnstorybook.com/pull/466)
- [Angular: Fix support for non-roman alphabets in story titles](https://github.com/storybookjs/storybook/pull/16931)
- [(fix) Enable reg-cli to delete images whose name contain glob characters](https://github.com/reg-viz/reg-cli/pull/401)

### Leveraging English Skills for Information Gathering and In-House Knowledge Sharing

Based on my experience as a Japanese language teacher, I have acquired the ability to tailor explanations to the audience's level of understanding and to communicate smoothly with people from different cultural backgrounds. These skills have been useful in contributing to OSS and sharing overseas technical information with my team.

### Reference Links

- [Angular向けStorybookのチュートリアルを日本語訳しました(Japanese only)](https://zenn.dev/nagashima/articles/c49c1f43209dc3)
- [Angular/Ionic で Storybook を試してみた(Japanese only)](https://zenn.dev/nagashima/articles/a5d7d81389eed1)
- [bug: ion-router-outlet not marked aria-hidden when multiple overlays are presented and some dismissed](https://github.com/ionic-team/ionic-framework/issues/28180)
- [bug: unintended re-focus to input after selecting clear input button with iOS VoiceOver](https://github.com/ionic-team/ionic-framework/issues/29358)
