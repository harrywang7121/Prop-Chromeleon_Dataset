# Prop-Chromeleon: Generation Results and Review Interface

Research materials accompanying *Prop-Chromeleon: Adaptive Haptic Props in Mixed Reality through Generative Artificial Intelligence* (DIS 2026).

[Paper](https://doi.org/10.1145/3800645.3812978) · [Project](https://haoyu-wang.me/Haptic) · [arXiv](https://arxiv.org/abs/2605.00804)

## Preview one object, two prompts

Start with [the same reference object (000)](000/rendered_pic.png), then compare the two generated outputs: [Spaceship](000/Spaceship/0/render.mp4) and [Dragon](000/Dragon/0/render.mp4). Open the files directly on GitHub without cloning the dataset.

These videos show generation results, not live headset tracking. See [Scope and reuse](#scope-and-reuse) for what the release covers.

## What is included?

This repository provides rendered images, videos, a prompt manifest, and a browser-based interface for reviewing generated outputs. It supports inspection of prompt fidelity in shape-aware generation for passive haptic props in mixed reality. It is not a complete reproduction package for the MR system.

The manifest contains 800 object–prompt entries across directories `000`–`099`. Directories `000`–`049` use the same eight prompts; directories `050`–`099` contain object-specific prompts. The original study description and interpretation of these conditions should be taken from the paper.

### File structure

- `output.json`: maps numbered directories to prompt folders.
- `<id>/rendered_pic.png`: reference image shown by the review interface.
- `<id>/<prompt>/0/render.mp4`: generated-output video loaded by the interface.
- `Index.html`: local review interface.

## How to view

Clone the repository. From its root directory, run `python -m http.server 8000`, then open `http://localhost:8000/Index.html`. The capital `I` matters on case-sensitive systems. Serve from the repository root because the interface uses root-relative media paths.

## Review and export

Each output receives three binary ratings: recognizable prompt elements, requested attributes such as color or texture, and overall intended theme. Exported CSV columns are `Original Object`, `Prompt`, `Recognizable`, `Adjectives`, and `Overall`; ratings use `1` for yes and `0` for no.

**Ratings remain in the current browser page. Export the CSV before refreshing or closing; reopening does not restore prior ratings. The review order is shuffled on each load. A CSV download is triggered after the final item.**

## Scope and reuse

These files allow inspection of the released outputs; they do not by themselves reproduce generation, tracking, geometric evaluation, or the user study. An explicit reuse license has not yet been specified in this repository. Availability on GitHub should not be interpreted as permission to redistribute, train on, or commercially reuse the materials. Underlying source assets may have separate terms.

## Citation

Haoyu Wang, Fengyuan Zhu, Bingjian Huang, Zhecheng Wang, and Ludwig Sidenmark. 2026. *Prop-Chromeleon: Adaptive Haptic Props in Mixed Reality through Generative Artificial Intelligence*. DIS ’26, 3074–3088. https://doi.org/10.1145/3800645.3812978

---

## Read First
This dataset is produced by the "Prop-Chromeleon" system and includes images, videos, and an HTML file for conducting binary tests and collecting results.
The dataset includes two comparison groups: 000-049 and 050-099. 
Both use the same 50 base models as prop, randomly selected from each category in ShapeNet (https://shapenet.org/) to ensure a diverse range of shapes.
The groups differ in their prompts: the first group uses eight consistent prompts across all models, whereas the second group has customized prompts tailored to each model’s specific shape. ticipants will evaluate the system's effectiveness by assessing each group's success or failure.

Participants will evaluate the system's effectiveness by assessing each group's success or failure.
The evaluation time may vary, typically around 90 minutes, depending on the speed of judgment.


## Instructions
The evaluation platform is hosted on a local HTML server to enhance stability. 
Each page displays the prompt, the original image, and the video result. 
Participants should judge the results based on the following criteria:  
**Criteria**: 
- **Does the model include the main elements from the prompt?**
- **Does the model accurately represent specific features from the prompt, like color or texture?**
- **Does the model reflect the intended theme of the prompt?**

<img src="WebScreenshot.png" alt="Example Image" style="max-width: 500px;">

## Launch
First, clone this dataset to your local (Cloning this repository requires 900MB of space.)
then start a local web server:
   ```bash
   python -m http.server  
   ```
Now the test will be running at: http://localhost:8000/Index.html


## Instructions
- Ratings remain in the current browser page. You can manually export current results as a CSV file at any point. Export before refreshing or closing; reopening does not restore prior ratings.  
- But please be aware that the 800 groups are displayed in a random order each visit, so the sequence may change if you leave and return to the website.   
- We choose local server for stability, but it's important to allocate enough time to complete the session in one sitting (approximately 90 minutes).   
- A pop-up reminder warns before exit. A CSV download is triggered once you finish all 800 groups; this is not persistent automatic saving.   
- The page will remain active even after reaching 800 evaluations or manual saving.  
- You can use keyboard shortcuts 'Y' for yes and 'N' for no.

## Calibration
For calibration, we give three typical groups for each success/fail: 

**Failure**:
1. Prompt: A red mushroom    
<img src="fail1.png" style="width: 256px;">  <img src="fail1.gif" style="width: 256px;">  

2. Prompt: A talking cactus with a sombrero  
<img src="fail2.png" style="width: 256px;">  <img src="fail2.gif" style="width: 256px;">

3. Prompt: Dragon  
<img src="fail3.png" style="width: 256px;">  <img src="fail3.gif" style="width: 256px;">



**Success**:
1. Prompt: Spaceship  
<img src="success1.png" style="width: 256px;">  <img src="success1.gif" style="width: 256px;">

2. Prompt: Pink jar with woven texture  
<img src="success2.png" style="width: 256px;">  <img src="success2.gif" style="width: 256px;">

3. Prompt: Smart Home Central Hub  
<img src="success3.png" style="width: 256px;">  <img src="success3.gif" style="width: 256px;">
