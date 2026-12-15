# Ex08 Event Registration Web Application
## Date:13.12.2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
LOGIN HTML
```
    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><img class="sec-logo" src="img/sec-logo-1.png" />
<div class="rectangle" ></div>
<div class="text-wrapper" >LOGIN TO YOUR ACCOUNT</div>
<div class="div" >PASSWORD:</div>
<div class="text-wrapper-2" >USERNAME:</div>
<div class="text-wrapper-3" >LOGIN TO SAVEETHA.XY.IN</div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div></div>
</body>
</html>
```
STYLE.CSS
```
.android-medium {
  background-color: #fdf8b2;
  width: 100%;
  min-width: 1071px;
  min-height: 1234px;
  position: relative;
}

.android-medium .sec-logo {
  position: absolute;
  top: 0;
  left: 0;
  width: 1071px;
  height: 219px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.android-medium .rectangle {
  position: absolute;
  top: 430px;
  left: 182px;
  width: 707px;
  height: 608px;
  background-color: #a7e0ef;
}

.android-medium .text-wrapper {
  position: absolute;
  top: 918px;
  left: 308px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .div {
  position: absolute;
  top: 781px;
  left: 229px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper-2 {
  position: absolute;
  top: 644px;
  left: 229px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper-3 {
  position: absolute;
  top: 494px;
  left: 308px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle-2 {
  position: absolute;
  top: 635px;
  left: 469px;
  width: 359px;
  height: 53px;
  background-color: #ffffff;
}

.android-medium .rectangle-3 {
  position: absolute;
  top: 780px;
  left: 469px;
  width: 359px;
  height: 45px;
  background-color: #ffffff;
}
```
EVENT PAGE HTML
```
    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><div class="text-wrapper" >EVENT DAY - O1</div>
<p class="element-SPACE-SHOW" ><span class="span" >3D SPACE SHOW<br/><br/><br/>TRADITIONAL MUSIC CONCERT<br/><br/><br/>TAMIL PATTIMANDRAM<br/><br/><br/>RANGOLI COMPETITION<br/><br/><br/>DJ EVENING<br/></span>
<span class="text-wrapper-2" ></span></p>
<img class="image" src="img/image-2.png" /></div>
</body>
</html>
```

## OUTPUT:
<img width="1920" height="1080" alt="Screenshot (63)" src="https://github.com/user-attachments/assets/0e923833-14b6-4f18-b074-cc46dfde1181" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
