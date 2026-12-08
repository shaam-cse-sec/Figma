# Figma
Ex08 Event Registration Web Application
Date:
AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

UI DESIGN TOOL:
Figma

DESIGN STEPS:
Step 1:
Use frames to represent screens or sections.

Step 2:
Add column grids for consistent spacing and alignment.

Step 3:
Insert shapes, text, buttons, and icons.

Step 4:
Use Auto Layout for flexible, responsive design.

Step 5:
Define color, text, and effect styles globally for consistency.

Step 6:
Name layers logically and group related elements.

Step 6:
Link frames to show navigation or interactions.

Step 7:
Select the specific frame while generating code using Anima plugin.

CODE:

index.html:


~~~<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="desktop" ><div class="hackathon-event" >Hackathon event <br/>&nbsp;&nbsp;&nbsp;&nbsp;Registration</div>
<div class="register-here-now" ><div class="text-wrapper" >Register here now</div></div></div>
</body>
</html>~~~

globals.css:


~~~@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter", "weight": "600", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter";
  src: local("Inter");
}~~~

style.css:


~~~.desktop {
  background-color: #ffffff;
  width: 100%;
  min-width: 1440px;
  min-height: 1024px;
  display: flex;
  flex-direction: column;
  gap: 259px;
}

.desktop .hackathon-event {
  margin-left: 174px;
  width: 1152px;
  height: 314px;
  margin-top: 224px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 143px;
  text-align: center;
  letter-spacing: 0;
  line-height: 157.3px;
}

.desktop .register-here-now {
  display: inline-flex;
  margin-left: 579px;
  width: 282px;
  height: 74px;
  position: relative;
  align-items: center;
  justify-content: center;
  padding: 20px 36px;
  background-color: var(--gather-ink);
  border-radius: 12px;
  overflow: hidden;
}

.desktop .text-wrapper {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: var(--gather-heading-2-font-family);
  font-weight: var(--gather-heading-2-font-weight);
  color: var(--gather-white);
  font-size: var(--gather-heading-2-font-size);
  letter-spacing: var(--gather-heading-2-letter-spacing);
  line-height: var(--gather-heading-2-line-height);
  white-space: nowrap;
  font-style: var(--gather-heading-2-font-style);
}~~~

styleguide.css:


~~~:root {
  --gather-ink: rgba(23, 43, 40, 1);
  --gather-muted: rgba(88, 107, 101, 1);
  --gather-paper: rgba(246, 247, 242, 1);
  --gather-white: rgba(255, 255, 255, 1);
  --gather-forest: rgba(23, 63, 53, 1);
  --gather-lime: rgba(214, 240, 106, 1);
  --gather-line: rgba(221, 227, 220, 1);
  --gather-display-font-family: "Inter", Helvetica;
  --gather-display-font-weight: 600;
  --gather-display-font-size: 72px;
  --gather-display-letter-spacing: 0px;
  --gather-display-line-height: 139.9999976158142%;
  --gather-display-font-style: normal;
  --gather-heading-1-font-family: "Inter", Helvetica;
  --gather-heading-1-font-weight: 600;
  --gather-heading-1-font-size: 40px;
  --gather-heading-1-letter-spacing: 0px;
  --gather-heading-1-line-height: 139.9999976158142%;
  --gather-heading-1-font-style: normal;
  --gather-heading-2-font-family: "Inter", Helvetica;
  --gather-heading-2-font-weight: 600;
  --gather-heading-2-font-size: 24px;
  --gather-heading-2-letter-spacing: 0px;
  --gather-heading-2-line-height: 139.9999976158142%;
  --gather-heading-2-font-style: normal;
  --gather-body-font-family: "Inter", Helvetica;
  --gather-body-font-weight: 400;
  --gather-body-font-size: 16px;
  --gather-body-letter-spacing: 0px;
  --gather-body-line-height: 139.9999976158142%;
  --gather-body-font-style: normal;
  --gather-label-font-family: "Inter", Helvetica;
  --gather-label-font-weight: 500;
  --gather-label-font-size: 14px;
  --gather-label-letter-spacing: 0px;
  --gather-label-line-height: 139.9999976158142%;
  --gather-label-font-style: normal;
  --gather-caption-font-family: "Inter", Helvetica;
  --gather-caption-font-weight: 400;
  --gather-caption-font-size: 12px;
  --gather-caption-letter-spacing: 0px;
  --gather-caption-line-height: 139.9999976158142%;
  --gather-caption-font-style: normal;
  --gather-card-elevation: 0px 8px 32px 0px rgba(10, 31, 23, 0.06);
}
~~~

OUTPUT:

<img width="788" height="510" alt="Screenshot 2026-12-05 194512" src="https://github.com/user-attachments/assets/7f6532a6-2b6b-4a1d-850c-3c98af4f56e4" />
<img width="837" height="582" alt="Screenshot 2026-12-05 194535" src="https://github.com/user-attachments/assets/7e07d043-c3de-4462-9698-c0b875f3fcd5" />
<img width="827" height="587" alt="Screenshot 2026-12-05 194553" src="https://github.com/user-attachments/assets/6395d775-8569-4d7e-ba8f-8444418ff82c" />
<img width="832" height="590" alt="Screenshot 2026-12-05 194610" src="https://github.com/user-attachments/assets/7a5740cd-3aa0-4034-8f58-bb1b7526c2a1" />
<img width="833" height="590" alt="Screenshot 2026-12-05 194635" src="https://github.com/user-attachments/assets/6d625675-b03b-4648-ba29-bf1793d588f5" />
<img width="832" height="590" alt="Screenshot 2026-12-05 194610" src="https://github.com/user-attachments/assets/020ec88c-ade2-47ca-885d-e44ea5eda242" />
<img width="858" height="231" alt="Screenshot 2026-12-05 194723" src="https://github.com/user-attachments/assets/3e275216-6740-48a6-aa46-8de9c09d484a" />













RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
