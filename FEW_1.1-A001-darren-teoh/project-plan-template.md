
# Project Plan

Use this plan before and during project work. The details below are based on my own Portfolio and Piano World website projects.

---

## My Portfolio

| **Decision** | **My plan** |
|---|---|
| Site purpose | Introduce myself, my skills, achievements, and website projects. Give visitors a simple way to learn about me and contact me. |
| Audience | People who want to know more about me, my skills, and the projects I have made. |
| Pages or sections | `index.html` for the main portfolio and `about.html` for the About Me page. The portfolio includes Home, About Me, My Skills, Achievements, and Contact Me. |
| Colours and fonts | White, light grey, and dark blue. Arial or a similar sans-serif font for easy reading. |
| Layout method | HTML and CSS with Bootstrap 5.3.9. Bootstrap containers, rows, and columns organise the content. |
| Main responsive change | On smaller screens, columns stack vertically and content fits the screen. On larger screens, related content can appear side by side. |

### Page or section plan

| **Page or section** | **Main content** | **Asset needed** |
|---|---|---|
| Home (`index.html`) | Welcome area introducing me and linking to other parts of the portfolio. | Portfolio hero image, if used. |
| About Me (`about.html`) | A short introduction about me. | `images/portfolio-desk` and `images/portfolio-background` (confirm file extensions and paths). |
| My Skills | Skills and abilities I want visitors to know about. | Icons or images, if used. |
| Achievements | Achievements or work I want visitors to notice. | Images or screenshots, if included. |
| Contact Me | Contact information and a form with Name, Email, and Message fields. | No special asset required. A working form needs a backend or form service to send messages. |

---

## Website of Interest — Piano World

| **Decision** | **My plan** |
|---|---|
| Topic | Piano World — a website introducing the piano and explaining its types, features, learning process, benefits, and history. |
| Site purpose | Help visitors understand the piano, learn about different piano types and features, discover the benefits of playing, and read about piano history. |
| Audience | People interested in the piano, including beginners and people who want to learn more about the instrument. |
| Pages or sections | One-page website with Home (`#home`), Piano Types (`#types`), Features (`#features`), Learn Piano (`#learn`), Benefits (`#benefits`), and History (`#history`). |
| Colours and fonts | Black (`#171717`), white (`#FFFFFF`), off-white (`#F8F6F2`), gold (`#BD9145` / `#D6AD60`), and dark text (`#302B2B`). Font: Arial, sans-serif. |
| Layout method | HTML and custom CSS with Bootstrap 5.3.9. Bootstrap containers, rows, and columns organise content. CSS styles the hero background, cards, images, video, buttons, and responsive layout. |
| Main responsive change | On mobile, cards and content columns stack. On wider screens, cards and text can appear side by side. Image and video sizes are adjusted for smaller screens. |

### Page or section plan

| **Page or section** | **Main content** | **Asset needed** |
|---|---|---|
| 1. Home (`#home`) | Hero area introducing Piano World and the piano. | `images/Piano-Background.png` |
| 2. Piano Types (`#types`) | Grand Piano, Upright Piano, and Digital Piano cards. | `images/Grand-Piano.jpg`, `images/Upright-Piano.jpg`, `images/Digital-Piano.jpg` |
| 3. Features (`#features`) | Explains piano keys, pedals, and sound. | `images/Feature.png` |
| 4. Learn Piano (`#learn`) | Basic learning steps, such as learning the keys and practising simple songs. | No special asset required unless used. |
| 5. Benefits (`#benefits`) | Explains benefits of playing piano and includes a piano video. | Video in `images/`. The discussed path was `images/Piano-Video.mp4`; confirm the actual filename. |
| 6. History (`#history`) | Explains that Bartolomeo Cristofori invented the first piano in Italy around 1700 and why this was important. | A suitable external piano-history reference link. |

---

## Asset list

Update the source and permission details to match the actual files used in the final projects.

| **Site** | **File name or asset** | **Where it came from** | **Permission or licence note** | **How it is used** |
|---|---|---|---|---|
| My Portfolio | `images/portfolio-desk`, `images/portfolio-background` | Image files used in my portfolio image-hero exercise; confirm the original source. | Record whether each image is my own work or sourced elsewhere, and follow its licence requirements. | Main portfolio image and decorative background. |
| My Portfolio | Other images or screenshots, if included | My own files or the original source of each asset. | Check permission and add credit if required. | Used in the final portfolio pages. |
| Piano World | `images/Piano-Background.png` | Project image folder; record the original source. | Check image source and permission. | Home hero background. |
| Piano World | `images/Grand-Piano.jpg`, `images/Upright-Piano.jpg`, `images/Digital-Piano.jpg` | Project image folder; record each original source. | Check image sources and permission. | Piano Types cards. |
| Piano World | `images/Feature.png` | Project image folder; record the original source. | Check image source and permission. | Features section image. |
| Piano World | `images/Piano-Video.mp4` | Project video folder; record whether it is my own recording or from another source. | Check permission and credit requirements if it is not my own video. | Benefits section video. |

---

## Problems to check early

| **Problem** | **How I will check it** | **Fix or backup plan** |
|---|---|---|
| Broken image or video paths | Open the pages and check that every image and video loads. Check spelling, capital letters, extensions, and folder paths. | Correct the `src` or CSS `url()` path and make sure the file is in the correct folder. |
| Navigation links do not work | Click every navbar link and check that it reaches the correct section or page. | Match each `href` with the correct section `id` or page filename. |
| Layout does not fit mobile | Use browser DevTools at mobile, tablet, and desktop widths. Look for overflow, overlapping items, and sideways scrolling. | Adjust Bootstrap columns, spacing, widths, and CSS media queries. |
| Video is too large or does not play | Test the Benefits video and check its dimensions and source path. | Adjust `.benefit-video` CSS and confirm the MP4 filename and path. |
| Contact form does not send messages | Test the form and check whether a backend or form service is connected. | Connect a submission service if required; otherwise treat it as a front-end form only. |
| Missing content or broken external links | Compare the final pages with this plan and click all external links. | Add missing content and replace broken or unsuitable links. |

---

## Presentation notes

### My Portfolio

- **Purpose:** Introduce myself, show my skills and achievements, and let visitors find my contact information.
- **Design choice:** Use white, light grey, and dark blue with Arial text to keep the portfolio clear and easy to read.
- **Code to explain:** Show Bootstrap `container`, `row`, and `col` and explain how they arrange content in columns on wide screens and stack it on smaller screens.

### Website of Interest — Piano World

- **Purpose:** Introduce the piano and explain its types, features, learning process, benefits, and history.
- **Design choice:** Use a black, white, and gold colour theme to give the website a piano-inspired appearance. Gold is used for highlights and buttons.
- **Code to explain:** Show the `.piano-card` styles for the Grand Piano, Upright Piano, and Digital Piano cards, or the `.benefit-video` rule that controls the video size.

### One technical fix to demonstrate

- **Problem:** The video in the Benefits section was taking up too much space.
- **Change:** Add a `.benefit-video` CSS rule to control its width and height, centre it, and round its corners.
- **How I will check it:** Play the video and check it at desktop and mobile widths. Make sure it is not stretched or cut off and that the file path is correct.
 