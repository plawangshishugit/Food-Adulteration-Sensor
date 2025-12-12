# **Dual-Band CSRR-Loaded Microwave Sensor With Machine Learning–Assisted Classification for Edible Oil Adulteration Detection**

---

# **📘 Abstract**

This project presents a compact dual-band microwave sensor integrated with a machine-learning (ML) classification framework for identifying adulteration in edible oils. The sensor uses a pair of complementary split-ring resonators (CSRRs) embedded beneath a microstrip transmission line. When an oil sample is placed inside a PLA sample holder above the sensor, perturbations in resonant frequencies, notch depths, quality factors, and fractional bandwidths are measured across two operating bands.

Dual-band resonance provides richer dielectric signatures compared to conventional single-band sensors. A physics-informed ML model is developed using *delta-physics* features—capturing relative shifts, cross-band interactions, and Q-factor variations—achieving **92% accuracy** across four oil classes (Castor, Mustard, Olive, Flaxseed). The model is lightweight, interpretable (via SHAP analysis), and deployable in real-world environments such as food safety laboratories and on-site adulteration screening systems.

---

# **📁 Repository Structure**

```
├── sensor_design/        # All sensor images & dimension diagrams
├── data/                 # Raw frequency sweep CSVs (C, F, M, O)
├── notebooks/            # Jupyter notebooks for feature extraction & ML
├── models/               # Trained XGBoost model
├── results/              # Confusion matrix, feature importance plots
├── README.md             # (This file)
```

---

# **1. Introduction**

Food adulteration is a growing public-health concern, especially in edible oils. Traditional chemical analysis methods (GC-MS, chromatography) require laboratory setups and are time-consuming. Microwave resonator-based sensing offers an attractive alternative due to:

* **Non-destructive measurement**
* **Low cost and portability**
* **Sensitivity to dielectric variations**
* **Fast measurement cycle (≈ 1–2 seconds)**

Dielectric properties—permittivity (εᵣ) and loss tangent (tan δ)—change significantly between pure and adulterated oils. The dual-band CSRR sensor enhances sensitivity by providing two independent resonant features for classification.

A machine-learning model trained on extracted resonance parameters enables fully automated oil classification.

---

# **2. Sensor Design**

## **2.1 Microstrip Transmission Line With CSRR Loading**

A microstrip transmission line (25 mm length, 4.5 mm width) carries the excitation signal, while CSRR structures etched on the ground plane create sharp resonant notches.

<p align="center">
  <img  width="450" src="https://github.com/user-attachments/assets/af83492a-954a-4f2f-b7c7-532d2dcc16d9" />
  <br>
  <em>Top view of the microstrip transmission line showing dimensions, the CSRR window, and the sample interface.</em>
</p>


---

## **2.2 Ground Plane With Triple-CSRR Structure**

The ground plane contains three CSRR units:

* One **central CSRR** (dual-band generator)
* Two **side CSRRs** (stabilizing the field and improving sensitivity)

<p align="center">
<img  width="450" alt="image" src="https://github.com/user-attachments/assets/2472f6d9-fefd-4a42-9fb6-cabe6a7336ab" />
<br>
<em>Ground plane showing single-band and dual-band CSRR configurations.</em>
</p>

---

## **2.3 PLA Sample Holder (3D Printed)**

A PLA enclosure with internal cavity (10 mm × 11 mm) is used to place the oil sample above the sensitive region.

<p align="center">
<img  width="450"  alt="image" src="https://github.com/user-attachments/assets/ae550dd0-7676-4a6f-b8de-e58ebef6be61" />
<br>
<em>PLA sample holder positioned above the transmission line for dielectric interaction.</em>
</p>

---

# **3. Measurement Workflow**

## **Step 1: Place Sensor + PLA Box + Fill Oil Sample**

User pours sample (1 mm to 10 mm height) into the PLA box.

## **Step 2: Perform Microwave Sweep (1.5–4 GHz)**

The VNA generates |S₂₁| vs. frequency response containing **two notches**:

* **Band 1 (≈ 2.05–2.12 GHz)**
* **Band 2 (≈ 2.40–2.55 GHz)**

<p align="center">
<img  width="450" alt="image" src="https://github.com/user-attachments/assets/58e23736-652a-4fd2-8999-df80e13bb95b" />
<br>
<em>Dual-band S₂₁ curves for various sample heights.</em>

---

# **4. Feature Extraction (Dual-Band Delta-Physics)**

For each band, the following were extracted:

| Feature                    | Description                         |
| -------------------------- | ----------------------------------- |
| f_res                      | Resonant frequency                  |
| f_low, f_high              | −3 dB points                        |
| bandwidth = f_high − f_low | Bandwidth                           |
| depth_dB                   | Notch depth                         |
| Q = f_res / bandwidth      | Quality factor                      |
| logQ                       | Log-scaled stability representation |

### **Delta-physics innovation**

We compute:

* **Inter-band ratios** (e.g., BW₂/BW₁)
* **Cross-band deltas** (e.g., ΔlogQ = logQ₂ − logQ₁)
* **Relative shifts** (e.g., f_low_rel₂)

These increase the separability between oils with similar εᵣ but different tan δ.

---

# **5. Machine Learning Model**

## **Model Used:** **XGBoost Multi-Class Classifier**

### **Training Dataset**

* Oils: Castor, Mustard, Olive, Flaxseed
* 400 samples × 2 bands × multiple heights
* 24 engineered features

## **Training Accuracy:** 93%

## **Test Accuracy:** **91.67% (4-class)**

### **Confusion Matrix**

<p align="center">
  <img src="results/confusion_matrix.png" width="450">
  <br>
  <em>4-class confusion matrix showing high purity and adulteration discrimination.</em>
</p>


### **Feature Importance Plot**

<p align="center">
  <img src="results/feature_importance.png"  width="450">
  <br>
  <em>Top 20 features ranked by XGBoost gain.</em>
</p>


Top features:

```
logBW_ratio_21        : 0.2951
bandwidth_GHz2        : 0.1120
dlogQ_cross           : 0.0984
f_low_rel2            : 0.0981
logQ2                 : 0.0630
dDepth2               : 0.0463
dlogQ2                : 0.0431
depth_dB2             : 0.0326
dBW2                  : 0.0259
df_res1               : 0.0249
...
```

---

# **6. Model Interpretation (SHAP Analysis)**

<p align="center">
  <img src="results/shap_interactions.png"  width="450">
  <br>
  <em>SHAP interaction plot highlighting how dual-band features jointly influence predictions.</em>
</p>


Key findings:

* Band-2 features dominate separability.
* logBW_ratio_21 is the strongest discriminator.
* Cross-band Q interactions help differentiate Olive vs. Flaxseed (similar εᵣ).

---

# **7. How to Use This Model**

## **Step 1: Prepare the Sensor**

* Place PLA box on the transmission line.
* Pour 1–10 mm oil sample.

## **Step 2: Collect S-parameters**

```
Freq range: 1.5–4.0 GHz  
Resolution: 1–3 MHz  
Output: CSV file with Freq (GHz) and |S21| dB  
```

## **Step 3: Run Processing Script**

```bash
python extract_features.py sample.csv
python classify.py features.json
```

## **Step 4: Get Prediction**

Output format:

```
Predicted Class: Mustard Oil
Confidence Score: 0.92
```

---

# **8. Materials Used (Dielectric Properties)**

| Material       | εᵣ              | tan δ |
| -------------- | --------------- | ----- |
| FR-4 substrate | 4.4             | 0.02  |
| Copper         | σ = 5.8×10⁷ S/m | —     |
| PLA Box        | 3.2             | 0.01  |
| Castor oil     | 4.80            | 0.03  |
| Mustard oil    | 3.91            | 0.32  |
| Olive oil      | 3.10            | 0.33  |
| Flaxseed oil   | 2.40            | 0.03  |


---

# **9. Results Summary**

✔ **Accuracy:** **91.67% (4-class)** <br>
✔ **F1-score (avg):** **0.92** <br>
✔ **Band-2 features dominate classification** <br>
✔ **Physics-guided features outperform raw-signal ML** <br>
✔ **Sensor detects adulteration reliably even at varying sample heights**

---

# **10. Conclusion**
<p align="justify"> This work presents a comprehensive and highly effective framework that unites <strong>advanced microwave sensing</strong> with <strong>physics-informed machine learning</strong> to address the critical challenge of edible oil adulteration. The proposed <strong>dual-band CSRR-loaded sensor</strong> demonstrates exceptional sensitivity to dielectric variations, enabling extraction of rich electromagnetic signatures that single-band sensors inherently fail to capture. By integrating these features with a carefully engineered <strong>delta-physics feature model</strong>, the system achieves <strong>over 91% accuracy</strong> across four oil categories representing a major leap in non-destructive food-quality assessment. </p>

Unlike traditional chemical-based testing methods, this solution is:
<ul>
  <li><strong>Fast</strong>, delivering results in seconds</li>
  <li><strong>Portable</strong>, requiring only a compact sensor and VNA</li>
  <li><strong>Cost-effective</strong>, with no chemical reagents or consumables</li>
  <li><strong>Repeatable</strong>, with stable dual-band resonances</li>
  <li><strong>Interpretable</strong>, through SHAP-based explainability</li>
  <li><strong>Scalable</strong>, enabling monitoring of adulteration levels across multiple heights and sample conditions</li>
</ul>


<p align="justify"> Importantly, the model’s interpretability confirms that the classifier relies on <strong>physically meaningful patterns</strong>, not black-box artifacts. Cross-band interactions, bandwidth ratios, resonance shifts, and Q-factor deltas parameters directly tied to permittivity (εᵣ) and loss tangent (tan δ) emerge as the most influential features, validating the scientific rigor of the approach. </p> <p align="justify"> Overall, this project delivers <strong>a complete end-to-end solution</strong>, from sensor design and numerical simulation to data acquisition, feature extraction, ML training, performance validation, and deployment. It demonstrates that microwave sensors, when enhanced with ML, can serve as <strong>powerful, real-world tools for combating food adulteration</strong>, enabling point-of-care diagnostics, industrial quality control, and affordable consumer-grade testing devices. </p>

This work lays a strong foundation for next-generation <strong>AI-assisted microwave sensing platforms</strong>, with future potential in:

<ul>
  <li>Quantitative adulteration percentage estimation</li>
  <li>Multi-adulterant detection</li>
  <li>Broader liquid-food authentication (milk, honey, ghee, etc.)</li>
  <li>On-device intelligence using tinyML</li>
  <li>Smartphone-based IoT test systems</li>
</ul>



Thus, the presented dual-band microwave sensor coupled with a physics-aware ML model represents a **significant advancement in food-quality monitoring**, with the potential to become a **reliable, accessible, and transformative technology** for ensuring purity and public health.

---

