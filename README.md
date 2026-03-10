# SkinScan 🔬
**Skin Condition Detection using a Phone Camera**

Made by: Shayla Tyagi | VIT University | Digital Image Processing Course

---

## 🔗 Try it here
👉 https://shaylatyagi.github.io/SkinScan/skinscan_app.html

---

## What does it do?
You upload a photo of your skin problem.
You answer a few questions — age, symptoms, how long it's been there.
SkinScan looks at the photo, analyses it, and tells you what the condition might be and what to do about it.

No app download. No sign up. Works on your phone too.

---

## How to use it
1. Open the link above
2. Fill in your details — name, age, skin type, etc.
3. Answer questions about the skin problem — symptoms, how long, etc.
4. Upload a clear photo of the affected area
5. Click Analyse — get your result in seconds

---

## What happens behind the scenes?
When you upload a photo, the app does not just "look" at it like a human.
It breaks the image down into numbers — every pixel has a value — and then runs maths on those numbers to find patterns.

Here is what happens step by step:

**Step 1 — Read the image**
The photo is loaded onto a canvas and converted to 200x200 pixels.
Each pixel becomes a number between 0 (black) and 255 (white).

**Step 2 — Find the lesion area**
We apply Otsu's Thresholding — an automatic technique that finds the best cutoff value to separate the dark (affected) part of the skin from the lighter (normal) part.
The percentage of dark pixels = lesion area.

**Step 3 — Find the edges**
We apply the Sobel operator — a filter that detects where colour changes sharply in the image.
Sharp changes = edges = boundaries of the lesion.
More edges = more irregular = could be more serious.

**Step 4 — Calculate irregularity**
We measure how much the pixel values vary across the whole image.
High variation = uneven texture = a sign of certain conditions like psoriasis or high-risk lesions.

**Step 5 — Match to a condition**
The three numbers we got (lesion area, edge density, irregularity) are combined with what you told us (age, symptoms, history) to match your case to one of these conditions:
- Acne
- Eczema
- Psoriasis
- Fungal Infection
- High Risk — see a doctor

**Step 6 — Personalise the result**
Your age, gender, skin type, triggers, and symptoms are used to add specific notes and suggestions just for you.

---

## Datasets used to understand skin conditions
We studied these real medical datasets to understand what different skin conditions look like in images:

| Dataset | What it contains | Link |
|---------|-----------------|------|
| ISIC Archive | 25,000+ dermoscopic skin images | https://www.isic-archive.com |
| HAM10000 | 10,015 labeled skin lesion images | https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/DBW86T |
| DermNet NZ | 23,000+ clinical skin photos across 26 conditions | https://dermnetnz.org/image-library |
| Kaggle Skin Dataset | ~5,000 smartphone skin photos | https://www.kaggle.com/datasets/kmader/skin-lesion-analysis-toward-melanoma-detection |

---

## Why no AI or deep learning?
This is a Digital Image Processing course — not a machine learning course.
The goal was to understand how images work at the pixel level and build something useful using that knowledge.
No neural network. No black box. Every step is explainable maths.

---

## Built with
HTML, CSS, JavaScript — everything runs in the browser, nothing is sent to any server.

---

## ⚠️ Important
This is a university project made for educational purposes.
It is not a medical diagnosis tool.
If you have a skin problem, please see a real dermatologist.
