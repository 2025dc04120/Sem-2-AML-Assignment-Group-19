# Group 19 — Pre-Submission Checklist (Set 4: Applied Machine Learning)

- **Group:** Group 19
- **Members:** `2025dc04120`, `2025dc04115`, `2025dc04116`
- **Assigned Problem:** Set 4 — Used Car Resale Price Prediction (`Set_4_Used_Car_Price_Prediction.csv`)
- **Submission Deadline:** **12 December 2026, 11:59 PM IST** (Strict — no late submissions accepted)
- **Do NOT include this README inside `Group19.zip`** (keep only the 4 required deliverables in the ZIP).

---

## 1. Mandatory Prayogshala (Lab) Execution & Screenshots (Worth 2 Marks)

Skipping this causes a **mandatory 2-mark deduction out of 10** regardless of code or report quality.

1. Log in to **Prayogshala (Lab)** and upload these two files into the same working directory:
   - `Group19_Set4_Used_Car_Price_Prediction.ipynb`
   - `Set_4_Used_Car_Price_Prediction.csv`
2. Click **Run All** in Prayogshala and verify that all 12 code cells execute cleanly with printed outputs and all 4 plots visible.
3. Capture **2–3 genuine full-window screenshots** that clearly show:
   - The **Prayogshala interface/header/navigation** (screenshots cropping out the Prayogshala UI will **not** be accepted).
   - Your executed notebook code, printed tables, and generated plots (recommended: Cells 1–5 EDA, Cells 7–8 Model Benchmark + Figure 3, and Cells 10–12 Tuned Lasso + Figure 4).
4. **Download the Prayogshala-executed `.ipynb`** (optional but recommended so the submitted notebook itself matches your Prayogshala run with all outputs saved).

---

## 2. Update Project Documentation & Re-Export PDF

1. Open `Group19_Set4_Project_Documentation.docx` in Microsoft Word.
2. Scroll to **Section 10 — Prayogshala Evidence**:
   - Delete the red dashed placeholder box.
   - Paste your 2–3 full-window Prayogshala screenshots clearly sized so both the Prayogshala UI and code/outputs are sharp and readable.
3. Review **Section 11 — Individual Contribution**:
   - Verify the responsibilities, actual work performed, and `/10` contribution ratings for `2025dc04120`, `2025dc04115`, and `2025dc04116` match your group's actual division of work.
   - Update ratings or wording if needed.
4. *(Optional)* If you re-ran the notebook in Prayogshala and outputs changed in any way (they shouldn't, since `random_state = 42` is fixed), verify the numbers match.
5. Export from Word using **File → Save As / Export → PDF**, overwriting:
   - `Group19_Set4_Project_Documentation.pdf`

---

## 3. Re-Export Code PDF (Only If You Modified the Notebook)

- `Group19_Set4_Code.pdf` is already generated from the executed notebook.
- If you make any edits to `Group19_Set4_Used_Car_Price_Prediction.ipynb` inside Prayogshala, re-export it (or print/save to PDF from Jupyter/Prayogshala) so `Group19_Set4_Code.pdf` matches the submitted `.ipynb` 1-to-1.
- Confirm the `.ipynb` still contains **only code cells, printed outputs, and plots** (no Markdown cells, theory, or narratives inside the notebook).

---

## 4. Rebuild `Group19.zip` & Verify Before Upload

Create/overwrite **`Group19.zip`** (exact filename required) containing **only these 4 files**:

1. `Group19_Set4_Used_Car_Price_Prediction.ipynb`
2. `Group19_Set4_Code.pdf`
3. `Group19_Set4_Project_Documentation.pdf`
4. `Set_4_Used_Car_Price_Prediction.csv`

Run this final verification checklist before submitting:

- [ ] `Group19.zip` opens cleanly with zero errors and contains all **4** required files (no `.docx`, no `README`, no extra files).
- [ ] Notebook `.ipynb` has all outputs & 4 figures preserved and **no Markdown cells**.
- [ ] `Group19_Set4_Code.pdf` matches the notebook and all text/tables/charts are readable.
- [ ] `Group19_Set4_Project_Documentation.pdf` has all **13 sections** in order, the **Individual Contribution table**, and genuine **Prayogshala UI screenshots** in Section 10.
- [ ] **Exactly one group member** (`2025dc04120`) submits `Group19.zip` on behalf of Group 19.

---

## 5. Viva / Evaluation Prep (For All 3 Members)

Every group member (`2025dc04120`, `2025dc04115`, `2025dc04116`) may be questioned individually on any part of the assignment. Make sure everyone can explain:

1. **Dataset Insights:** 200 synthetic records, zero missing/duplicate/IQR-outlier rows, `engine_cc` in 6 discrete tiers (`800`–`2000`), prices rounded to `₹5,000`, and **11 rows floored at `₹65,000`**.
2. **Why Linear/Lasso Beat Tree Models:** On `N_train = 160` with near-orthogonal features (`VIF <= 2.39`) and additive linear relationships (`car_age_years` `r = -0.777`, squared terms all non-significant `p >= 0.16`), Tuned Lasso (`alpha = 500`) generalized much better (`CV RMSE ~ ₹67.4k`, `Test R² = 0.917`) than Random Forest (`CV RMSE ~ ₹101.6k`, `Test R² = 0.791`) or Gradient Boosting (`CV RMSE ~ ₹85.0k`), and shrank the weak `Petrol` vs `CNG` contrast (`p = 0.796`).
3. **Why Domain Floor Clipping Was Used:** Unconstrained linear regression predicted `-₹32,953.82` on an extreme old/high-km test car; clamping predictions at the training minimum (`₹65,000`) improved Holdout Test RMSE (`₹57,192 → ₹55,055`), MAE (`₹45,369 → ₹42,920`), $R^2$ (`0.9166 → 0.9227`), and MAPE (`16.55% → 12.78%`) without test leakage.
4. **Metrics & Synthetic Caveat:** Why RMSE, MAE, $R^2$, and MAPE were used together, and why results apply strictly to this synthetic dataset (not real-world causal proof or live market performance).
