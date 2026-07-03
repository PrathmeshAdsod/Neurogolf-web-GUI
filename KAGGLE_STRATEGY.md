# Winning Strategy Guide for NeuroGolf 2026 (Kaggle)

This document provides a comprehensive breakdown of the NeuroGolf Lab repository and how you can leverage it effectively to win the high-stakes NeuroGolf 2026 Kaggle competition.

## 1. What is this Repository About?

NeuroGolf Lab is a specialized workbench tailored for solving ARC (Abstraction and Reasoning Corpus) tasks using **ONNX computation graphs** instead of raw code. It allows you to transform abstract grid puzzles into strictly validated ONNX models, which serve as the final submission format for the competition.

### Code Structure Breakdown
The repository is split into three main components:

1. **Frontend GUI (`client/`)**
   - **Tech Stack:** React, Vite, React Flow, Tailwind CSS.
   - **Purpose:** Provides a browser-based, visual node editor. It allows a human user to drag and drop nodes (like `Input`, `Constant`, `Where`, `Equal`), wire them together, and test transformations directly against the grid tasks.

2. **Backend Server (`server.py`)**
   - **Tech Stack:** Python 3.10+, FastAPI, ONNX, ONNX Runtime, Hugging Face Hub API.
   - **Purpose:** Acts as a compiler and a strict validation gate. When you export a graph from the GUI or headless script, `server.py`:
     - Compiles the JSON representation into an actual `.onnx` file.
     - Runs **ONNX Runtime** locally to strictly validate the graph against ARC training pairs (e.g., ensuring exact shape equivalence and color bounds).
     - Uploads the artifact to your Hugging Face model repository **only if validation passes**.

3. **Headless Agent Scripts (`scripts/agent_export.py`)**
   - **Purpose:** Enables programmatic, automated submissions. Instead of writing raw ONNX (which is highly error-prone), an AI agent or automated script generates a JSON definition of nodes and edges and posts it to the backend's `/api/export` endpoint. The backend handles compilation and strict validation.

---

## 2. How to Use This Repo to Win

To win NeuroGolf 2026, you must submit valid `.onnx` files that generalize over the hidden test set. This repository forces you to adopt a "test-driven" and "validation-first" approach.

### Step 1: Formulating a Transformation Hypothesis
For any given ARC task (e.g., `task276.json`), inspect the inputs and outputs. Ask yourself:
- Is this a simple color replacement?
- Does it require spatial movement (Crop, Pad, Resize)?
- Is there a conditional logic layer (`Where`, `Equal`)?

*Example Hypothesis for `task276`:*
"Every pixel with color `6` needs to be replaced with color `2`. All other pixels remain unchanged."

### Step 2: Constructing the ONNX Graph
You can construct the graph in two ways:

#### **Method A: The GUI Workflow (Human-in-the-Loop)**
1. Run the local backend (`bash start.sh`).
2. Open `http://127.0.0.1:8081` in your browser.
3. Select a task (e.g., `task276`).
4. Drag and drop nodes onto the canvas:
   - **Input** (Named handle: `input`)
   - **Constant** (Value: `6`)
   - **Constant** (Value: `2`)
   - **Equal** (Handles: `a`, `b`)
   - **Where** (Handles: `condition`, `true`, `false`)
   - **Output** (Handle: `input`)
5. Wire the graph:
   - `Input` -> `Equal.a`
   - `Constant(6)` -> `Equal.b`
   - `Equal` -> `Where.condition`
   - `Constant(2)` -> `Where.true`
   - `Input` -> `Where.false`
   - `Where` -> `Output`
6. Click **Export ONNX**. The backend compiles it, runs it against the training pairs, and uploads it if successful.

#### **Method B: Headless Agent Workflow (Automated)**
If you are generating solutions programmatically, you can use the `scripts/agent_export.py` helper script.

**Example Command:**
```bash
python3 scripts/agent_export.py --task task276 --color-remap '{"6":2}'
```
This script dynamically generates the JSON graph for the color remap, posts it to the backend compiler on `http://127.0.0.1:8081`, and triggers validation and export.

For custom logic, build a `graph.json` specifying your nodes and edges, then run:
```bash
python3 scripts/agent_export.py --task task010 --graph your_custom_graph.json
```

### Step 3: Pushing Complex Primitives
The compiler in `server.py` supports a variety of operations:
- **Pixel logic:** `Equal`, `Greater`, `Less`, `Where`, `Not`, `And`, `Add`, etc.
- **Global reductions:** `ReduceSum`, `ArgMax`
- **Spatial operations:** `Slice`, `Pad`, `Concat`, `Transpose`, `Tile`, `Resize`, `Conv`
- **Coordinate Grids:** `RowIndex`, `ColIndex`

To win the competition, you need to combine these operations creatively. For example, to identify horizontal symmetry, you might combine `Transpose`, `Equal`, and `ReduceSum`.

---

## 3. The Kaggle Submission Workflow

Do **not** upload manually crafted, untested ONNX files to Kaggle. You will burn your daily submission limits on broken models.

This repository guarantees that any file exported to your Hugging Face repo has passed validation.

### Final Submission Steps
1. **Develop & Validate:** Use the GUI or Headless script to generate `.onnx` artifacts for as many tasks as possible.
2. **Collect Validated Artifacts:** Pull the successful `.onnx` files that the backend produced.
3. **Zip and Submit:** Package your `.onnx` files into a zip file (e.g., `submission.zip`).
4. **Use the Kaggle CLI:**
   ```bash
   kaggle competitions submit -c neurogolf-2026 -f submission.zip -m "Validated NeuroGolf Lab artifacts for 50 tasks"
   ```
5. **Monitor Scores:**
   ```bash
   kaggle competitions submissions -c neurogolf-2026
   ```

### Important Rule for Kaggle Auth
Never commit your Kaggle API credentials (`kaggle.json`) or Hugging Face Tokens (`.env`) into this repo. Keep `kaggle.json` safely in `~/.kaggle/kaggle.json`. Keep `.env` strictly local.

---

## Summary
To win NeuroGolf 2026:
1. Treat `server.py`'s `/api/export` as the ultimate ground truth.
2. Build JSON node graphs (visually or via scripts) rather than direct ONNX.
3. Rapidly prototype hypotheses using `agent_export.py`.
4. Only submit to Kaggle the exact `.onnx` files that successfully exit the NeuroGolf Lab pipeline.
