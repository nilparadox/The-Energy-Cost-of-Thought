# ⚡ LandauerNet: The Energy Cost of Thought  
*A physics microscope for intelligence.*

---

### 🧠 What if learning isn’t free?

Every time a neural network learns, it erases uncertainty from its weights —  
and by **Landauer’s principle**, erasing a single bit of information costs a minimum energy of  
\[
E_{\text{bit}} = k_B T \ln 2
\]  
This project turns your GPU into a **thermodynamic laboratory**,  
measuring how close (or far) deep learning operates from the physical limit of computation.

---

## 🔬 What It Does
**LandauerNet** computes the *theoretical minimum energy* that any model must dissipate to learn,  
compares it to the *real GPU energy*, and visualizes the gap.

1. Train a neural network with `N` parameters.  
2. Measure the RMS change in weights → bits of uncertainty erased.  
3. Compute the **Landauer energy floor**  
   \[
   E_{\min} = \sum b_t k_B T \ln 2
   \]
4. Estimate GPU energy from power × time.  
5. Compare them →  
   \[
   \eta = \frac{E_{\min}}{E_{\text{real}}}
   \]

---

## 🧩 Results Snapshot

| Quantity | Symbol | Value |
|-----------|---------|--------|
| Parameters | N | 676 |
| Temperature | T | 300 K |
| Total bits erased | b | ≈ 8.9 × 10⁴ |
| Landauer limit | Eₘᵢₙ | 2.59 × 10⁻¹⁶ J |
| GPU energy used | Eᵣₑₐₗ | 4.13 J |
| Efficiency | η | 6.27 × 10⁻¹⁷ |

> That means deep learning today runs **10¹⁶× above the fundamental energy floor**.  
> The brain, by comparison, may operate up to **a billion times closer**.

---

## 📊 Figures

| Plot | Description |
|------|--------------|
| ![Training loss](training_loss.png) | Model training curve — convergence & entropy compression |
| ![Bits per epoch](bitsvsEpoch.png) | Information erased per epoch and cumulative bits |
| ![Energy comparison](theoraticalvsmeasured.png) | Theoretical vs actual learning energy |
| ![Efficiency](efficiency.png) | Landauer efficiency of training |

---

## 🧮 Theory in One Breath
> A neural net doesn’t just learn patterns — it **burns entropy**.  
>  
> As gradients collapse uncertainty, states vanish.  
> Each vanished bit costs \(k_B T \ln 2\) joules.  
>  
> **LandauerNet** watches that invisible cost:  
> the faint hum of physics beneath intelligence.

---

## 🧠 Why This Matters
- It connects **information theory**, **thermodynamics**, and **AI**.  
- It redefines *model efficiency* not as FLOPs, but as **entropy efficiency**.  
- It suggests future AI might one day be **thermodynamically optimized** —  
  learning at the cost of physics itself, not just computation.

---

## ⚙️ Run It Yourself

```bash
# clone the repo
git clone https://github.com/<your-username>/LandauerNet.git
cd LandauerNet

# open in Jupyter / Colab
jupyter notebook energy_limit.ipynb
