# From Chats to Integration: Meals of India

Hands-on notebook from the BamH1 workshop on using LLMs as functions inside Python code.

## What's in this repo

| File | What it is |
| --- | --- |
| `BamH1_MealsOfIndia_Pipeline.ipynb` | The whole workshop in one notebook|
| `README.md` | - |

## What you need

- A Google account (for Google Colab and the survey sheet)
You do not need to install anything on your computer. Colab runs the notebook in your browser.

## Open it in Google Colab: Download, then upload

1. On this page, click `BamH1_Combined_Pipeline.ipynb`.
2. Click the download icon (**Download raw file**) at the top right of the file view. Save it somewhere you can find it.
3. Go to https://colab.research.google.com and sign in.
4. In the **Open notebook** window, choose the **Upload** tab and select the file you just downloaded.
   (If no window appears, use **File > Upload notebook**.)


## Run it
1. **Run cells one at a time** with **Shift + Enter**, from top to bottom. Wait for each cell to finish before running the next.

The notebook runs the LLM calls in steps 5 to 11. The survey has about 50 responses, so the full run takes a few minutes and costs well under a dollar on the cheapest Claude model.

## How the notebook is organised

1. **Setup and first call.** Send one message to the LLM from Python.
2. **Why structure matters.** Free text can't be counted. A JSON schema forces the answer into a list.
3. **One helper, three tasks.** Each task has a prompt and a response schema:
   - `Food_item_classification`: meal description to food items
   - `ingredient_extraction`: food item to ingredients
   - `region_classification`: town to region
4. **Run it on real data.** Load the survey, call the LLM once per unique town and food item, and build a table.
5. **Analyse.** Heatmaps of region vs ingredient and meal timing vs ingredient. No more LLM calls here, only pandas.

## Troubleshooting

Shout out the error, someone will probably help you. 
