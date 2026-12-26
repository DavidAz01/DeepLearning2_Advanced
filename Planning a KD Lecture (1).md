# Planning a KD Lecture

---

Source: https://chatgpt.com/c/6b28aef5-71c4-83ed-b31b-8de01d1bee3e

---

Exported: 2026-12-25T17:38:35.173Z

---

Messages: 10

---

## 1. User

0 for A, higher for B there is no negative

---

## 2. ChatGPT

Correct.

- **Student A:** KL = 0, because the distributions are identical.
- **Student B:** KL > 0, because the distributions differ.
- KL divergence cannot be negative overall, although individual terms in its summation can be negative.

**Step 1/10 — Mathematical prerequisites**

 1.1 — Logits

 1.2 — Softmax

 1.3 — Logarithms

 1.4 — Entropy

 1.5 — Cross-Entropy

 1.6 — KL Divergence

Step 1 completed.
## **Step 2/10 — Classical supervised learning**

Before introducing KD, we need to understand exactly how an ordinary neural network learns.

![Image](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(237%2C%20237%2C%20237)%22%20viewBox%3D%220%200%20340%20222%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%2265%22%20y%3D%225%22%20width%3D%22210%22%20height%3D%2230%22%20rx%3D%225%22%20fill%3D%22%23477DAF%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%23477DAF%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2224%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EInput%20image%20(Cat)%3C%2Ftext%3E%3Cpath%20d%3D%22M170%2035%20V46%20m-3%20-4%20l3%204%20l3%20-4%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.5%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%2265%22%20y%3D%2246%22%20width%3D%22210%22%20height%3D%2230%22%20rx%3D%225%22%20fill%3D%22%23477DAF%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%23477DAF%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2265%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ENeural%20network%20%E2%80%94%20weights%20%CE%B8%3C%2Ftext%3E%3Cpath%20d%3D%22M170%2076%20V87%20m-3%20-4%20l3%204%20l3%20-4%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.5%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%2265%22%20y%3D%2287%22%20width%3D%22210%22%20height%3D%2230%22%20rx%3D%225%22%20fill%3D%22%23477DAF%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%23477DAF%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22106%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ELogits%20%E2%86%92%20Softmax%3C%2Ftext%3E%3Cpath%20d%3D%22M170%20117%20V128%20m-3%20-4%20l3%204%20l3%20-4%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.5%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%2265%22%20y%3D%22128%22%20width%3D%22210%22%20height%3D%2230%22%20rx%3D%225%22%20fill%3D%22%23477DAF%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%23477DAF%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22147%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EPrediction%3A%20%5B0.7%2C%200.2%2C%200.1%5D%3C%2Ftext%3E%3Cpath%20d%3D%22M170%20158%20V179%20m-3%20-4%20l3%204%20l3%20-4%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.5%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%2265%22%20y%3D%22179%22%20width%3D%22210%22%20height%3D%2230%22%20rx%3D%225%22%20fill%3D%22%23279587%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%23279587%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22198%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ECross-Entropy%20Loss%3C%2Ftext%3E%3Cpath%20d%3D%22M275%20194%20H322%20V61%20H275%20l5%20-4%20m-5%204%20l5%204%22%20stroke%3D%22%23279587%22%20stroke-width%3D%221.5%22%20stroke-dasharray%3D%224%203%22%20fill%3D%22none%22%2F%3E%3Ctext%20x%3D%22333%22%20y%3D%22130%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22%23279587%22%20transform%3D%22rotate(-90%20333%20130)%22%3EBackpropagation%3C%2Ftext%3E%3Cpath%20d%3D%22M10%20194%20H65%20l-5%20-4%20m5%204%20l-5%204%22%20stroke%3D%22%238496ae%22%20fill%3D%22none%22%2F%3E%3Ctext%20x%3D%2234%22%20y%3D%22175%22%20font-size%3D%229%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ETrue%20label%3C%2Ftext%3E%3Ctext%20x%3D%2234%22%20y%3D%22185%22%20font-size%3D%229%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E%5B1%2C0%2C0%5D%3C%2Ftext%3E%3C%2Fsvg%3E)The conventional training process consists of:

1. **Forward pass:** Generate a prediction.
2. **Loss calculation:** Compare the prediction with the ground truth.
3. **Backpropagation:** Calculate the gradients of the loss with respect to the weights.
4. **Optimization:** Update the weights to reduce the loss.

Mathematically, a basic gradient descent update is:

θnew=θold−η∇θL\theta_{\text{new}}=
\theta_{\text{old}}-\eta\nabla_\theta\mathcal LWhere θ\theta represents the model parameters and η\eta is the learning rate.

KD does not fundamentally change this training mechanism. **It changes the information provided to the loss function.**

### **Before we continue**

Are you comfortable with backpropagation, gradients and gradient descent, or should we cover them briefly before getting into KD itself?

---

## 3. User

Confident. I know GD, SGD etc, backpropogation chain-rule in general etc.. you can briefly remind but dont go deep we do know it, you can just make a quick quick quick reminder

---

## 4. ChatGPT

**Step 2/10 — Classical supervised learning**

### **Quick reminder**

- **Forward pass:** x→fθ(x)→y^x\rightarrow f_\theta(x)\rightarrow \hat y
- **Loss:** Calculate the error L(y,y^)\mathcal L(y,\hat y).
- **Backpropagation:** Calculate ∇θL\nabla_\theta\mathcal L using the chain rule.
- **Optimizer:** Update the parameters: θ←θ−η∇θL\theta\leftarrow\theta-\eta\nabla_\theta\mathcal L.

KD uses exactly the same mechanism, but introduces an additional source of supervision: the teacher.

 **Step 2 completed.**

## **Step 3/10 — Knowledge Distillation intuition**

**3.1 — Teacher and Student**

Suppose we have a large, well-trained model that is too computationally expensive to deploy.

We want a smaller model with comparable performance.

![Image](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(237%2C%20237%2C%20237)%22%20viewBox%3D%220%200%20160%20115%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cline%20x1%3D%2220%22%20y1%3D%2215%22%20x2%3D%2250%22%20y2%3D%2215%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%2215%22%20x2%3D%2250%22%20y2%3D%2236%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%2215%22%20x2%3D%2250%22%20y2%3D%2257%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%2215%22%20x2%3D%2250%22%20y2%3D%2278%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%2215%22%20x2%3D%2250%22%20y2%3D%2299%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Ccircle%20cx%3D%2220%22%20cy%3D%2215%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%2236%22%20x2%3D%2250%22%20y2%3D%2215%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%2236%22%20x2%3D%2250%22%20y2%3D%2236%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%2236%22%20x2%3D%2250%22%20y2%3D%2257%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%2236%22%20x2%3D%2250%22%20y2%3D%2278%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%2236%22%20x2%3D%2250%22%20y2%3D%2299%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Ccircle%20cx%3D%2220%22%20cy%3D%2236%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%2257%22%20x2%3D%2250%22%20y2%3D%2215%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%2257%22%20x2%3D%2250%22%20y2%3D%2236%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%2257%22%20x2%3D%2250%22%20y2%3D%2257%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%2257%22%20x2%3D%2250%22%20y2%3D%2278%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%2257%22%20x2%3D%2250%22%20y2%3D%2299%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Ccircle%20cx%3D%2220%22%20cy%3D%2257%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%2278%22%20x2%3D%2250%22%20y2%3D%2215%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%2278%22%20x2%3D%2250%22%20y2%3D%2236%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%2278%22%20x2%3D%2250%22%20y2%3D%2257%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%2278%22%20x2%3D%2250%22%20y2%3D%2278%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%2278%22%20x2%3D%2250%22%20y2%3D%2299%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Ccircle%20cx%3D%2220%22%20cy%3D%2278%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%2299%22%20x2%3D%2250%22%20y2%3D%2215%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%2299%22%20x2%3D%2250%22%20y2%3D%2236%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%2299%22%20x2%3D%2250%22%20y2%3D%2257%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%2299%22%20x2%3D%2250%22%20y2%3D%2278%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2220%22%20y1%3D%2299%22%20x2%3D%2250%22%20y2%3D%2299%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Ccircle%20cx%3D%2220%22%20cy%3D%2299%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2215%22%20x2%3D%2280%22%20y2%3D%2215%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2215%22%20x2%3D%2280%22%20y2%3D%2236%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2215%22%20x2%3D%2280%22%20y2%3D%2257%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2215%22%20x2%3D%2280%22%20y2%3D%2278%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2215%22%20x2%3D%2280%22%20y2%3D%2299%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Ccircle%20cx%3D%2250%22%20cy%3D%2215%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2236%22%20x2%3D%2280%22%20y2%3D%2215%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2236%22%20x2%3D%2280%22%20y2%3D%2236%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2236%22%20x2%3D%2280%22%20y2%3D%2257%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2236%22%20x2%3D%2280%22%20y2%3D%2278%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2236%22%20x2%3D%2280%22%20y2%3D%2299%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Ccircle%20cx%3D%2250%22%20cy%3D%2236%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2257%22%20x2%3D%2280%22%20y2%3D%2215%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2257%22%20x2%3D%2280%22%20y2%3D%2236%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2257%22%20x2%3D%2280%22%20y2%3D%2257%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2257%22%20x2%3D%2280%22%20y2%3D%2278%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2257%22%20x2%3D%2280%22%20y2%3D%2299%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Ccircle%20cx%3D%2250%22%20cy%3D%2257%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2278%22%20x2%3D%2280%22%20y2%3D%2215%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2278%22%20x2%3D%2280%22%20y2%3D%2236%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2278%22%20x2%3D%2280%22%20y2%3D%2257%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2278%22%20x2%3D%2280%22%20y2%3D%2278%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2278%22%20x2%3D%2280%22%20y2%3D%2299%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Ccircle%20cx%3D%2250%22%20cy%3D%2278%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2299%22%20x2%3D%2280%22%20y2%3D%2215%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2299%22%20x2%3D%2280%22%20y2%3D%2236%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2299%22%20x2%3D%2280%22%20y2%3D%2257%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2299%22%20x2%3D%2280%22%20y2%3D%2278%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2250%22%20y1%3D%2299%22%20x2%3D%2280%22%20y2%3D%2299%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Ccircle%20cx%3D%2250%22%20cy%3D%2299%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2215%22%20x2%3D%22110%22%20y2%3D%2215%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2215%22%20x2%3D%22110%22%20y2%3D%2236%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2215%22%20x2%3D%22110%22%20y2%3D%2257%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2215%22%20x2%3D%22110%22%20y2%3D%2278%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2215%22%20x2%3D%22110%22%20y2%3D%2299%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Ccircle%20cx%3D%2280%22%20cy%3D%2215%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2236%22%20x2%3D%22110%22%20y2%3D%2215%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2236%22%20x2%3D%22110%22%20y2%3D%2236%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2236%22%20x2%3D%22110%22%20y2%3D%2257%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2236%22%20x2%3D%22110%22%20y2%3D%2278%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2236%22%20x2%3D%22110%22%20y2%3D%2299%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Ccircle%20cx%3D%2280%22%20cy%3D%2236%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2257%22%20x2%3D%22110%22%20y2%3D%2215%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2257%22%20x2%3D%22110%22%20y2%3D%2236%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2257%22%20x2%3D%22110%22%20y2%3D%2257%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2257%22%20x2%3D%22110%22%20y2%3D%2278%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2257%22%20x2%3D%22110%22%20y2%3D%2299%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Ccircle%20cx%3D%2280%22%20cy%3D%2257%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2278%22%20x2%3D%22110%22%20y2%3D%2215%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2278%22%20x2%3D%22110%22%20y2%3D%2236%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2278%22%20x2%3D%22110%22%20y2%3D%2257%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2278%22%20x2%3D%22110%22%20y2%3D%2278%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2278%22%20x2%3D%22110%22%20y2%3D%2299%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Ccircle%20cx%3D%2280%22%20cy%3D%2278%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2299%22%20x2%3D%22110%22%20y2%3D%2215%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2299%22%20x2%3D%22110%22%20y2%3D%2236%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2299%22%20x2%3D%22110%22%20y2%3D%2257%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2299%22%20x2%3D%22110%22%20y2%3D%2278%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2299%22%20x2%3D%22110%22%20y2%3D%2299%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Ccircle%20cx%3D%2280%22%20cy%3D%2299%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2215%22%20x2%3D%22140%22%20y2%3D%2215%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2215%22%20x2%3D%22140%22%20y2%3D%2236%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2215%22%20x2%3D%22140%22%20y2%3D%2257%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2215%22%20x2%3D%22140%22%20y2%3D%2278%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2215%22%20x2%3D%22140%22%20y2%3D%2299%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Ccircle%20cx%3D%22110%22%20cy%3D%2215%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2236%22%20x2%3D%22140%22%20y2%3D%2215%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2236%22%20x2%3D%22140%22%20y2%3D%2236%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2236%22%20x2%3D%22140%22%20y2%3D%2257%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2236%22%20x2%3D%22140%22%20y2%3D%2278%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2236%22%20x2%3D%22140%22%20y2%3D%2299%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Ccircle%20cx%3D%22110%22%20cy%3D%2236%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2257%22%20x2%3D%22140%22%20y2%3D%2215%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2257%22%20x2%3D%22140%22%20y2%3D%2236%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2257%22%20x2%3D%22140%22%20y2%3D%2257%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2257%22%20x2%3D%22140%22%20y2%3D%2278%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2257%22%20x2%3D%22140%22%20y2%3D%2299%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Ccircle%20cx%3D%22110%22%20cy%3D%2257%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2278%22%20x2%3D%22140%22%20y2%3D%2215%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2278%22%20x2%3D%22140%22%20y2%3D%2236%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2278%22%20x2%3D%22140%22%20y2%3D%2257%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2278%22%20x2%3D%22140%22%20y2%3D%2278%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2278%22%20x2%3D%22140%22%20y2%3D%2299%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Ccircle%20cx%3D%22110%22%20cy%3D%2278%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2299%22%20x2%3D%22140%22%20y2%3D%2215%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2299%22%20x2%3D%22140%22%20y2%3D%2236%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2299%22%20x2%3D%22140%22%20y2%3D%2257%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2299%22%20x2%3D%22140%22%20y2%3D%2278%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Cline%20x1%3D%22110%22%20y1%3D%2299%22%20x2%3D%22140%22%20y2%3D%2299%22%20stroke%3D%22%23477DAF%22%20stroke-opacity%3D%22.16%22%2F%3E%3Ccircle%20cx%3D%22110%22%20cy%3D%2299%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3Ccircle%20cx%3D%22140%22%20cy%3D%2215%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3Ccircle%20cx%3D%22140%22%20cy%3D%2236%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3Ccircle%20cx%3D%22140%22%20cy%3D%2257%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3Ccircle%20cx%3D%22140%22%20cy%3D%2278%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3Ccircle%20cx%3D%22140%22%20cy%3D%2299%22%20r%3D%226%22%20fill%3D%22%23477DAF%22%2F%3E%3C%2Fsvg%3E)
### **Teacher**

Large, pretrained model![Image](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(237%2C%20237%2C%20237)%22%20viewBox%3D%220%200%20160%20115%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cline%20x1%3D%2240%22%20y1%3D%2236%22%20x2%3D%2280%22%20y2%3D%2236%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.3%22%2F%3E%3Cline%20x1%3D%2240%22%20y1%3D%2236%22%20x2%3D%2280%22%20y2%3D%2257%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.3%22%2F%3E%3Cline%20x1%3D%2240%22%20y1%3D%2236%22%20x2%3D%2280%22%20y2%3D%2278%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.3%22%2F%3E%3Ccircle%20cx%3D%2240%22%20cy%3D%2236%22%20r%3D%226%22%20fill%3D%22%23279587%22%2F%3E%3Cline%20x1%3D%2240%22%20y1%3D%2257%22%20x2%3D%2280%22%20y2%3D%2236%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.3%22%2F%3E%3Cline%20x1%3D%2240%22%20y1%3D%2257%22%20x2%3D%2280%22%20y2%3D%2257%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.3%22%2F%3E%3Cline%20x1%3D%2240%22%20y1%3D%2257%22%20x2%3D%2280%22%20y2%3D%2278%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.3%22%2F%3E%3Ccircle%20cx%3D%2240%22%20cy%3D%2257%22%20r%3D%226%22%20fill%3D%22%23279587%22%2F%3E%3Cline%20x1%3D%2240%22%20y1%3D%2278%22%20x2%3D%2280%22%20y2%3D%2236%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.3%22%2F%3E%3Cline%20x1%3D%2240%22%20y1%3D%2278%22%20x2%3D%2280%22%20y2%3D%2257%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.3%22%2F%3E%3Cline%20x1%3D%2240%22%20y1%3D%2278%22%20x2%3D%2280%22%20y2%3D%2278%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.3%22%2F%3E%3Ccircle%20cx%3D%2240%22%20cy%3D%2278%22%20r%3D%226%22%20fill%3D%22%23279587%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2236%22%20x2%3D%22120%22%20y2%3D%2236%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.3%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2236%22%20x2%3D%22120%22%20y2%3D%2257%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.3%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2236%22%20x2%3D%22120%22%20y2%3D%2278%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.3%22%2F%3E%3Ccircle%20cx%3D%2280%22%20cy%3D%2236%22%20r%3D%226%22%20fill%3D%22%23279587%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2257%22%20x2%3D%22120%22%20y2%3D%2236%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.3%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2257%22%20x2%3D%22120%22%20y2%3D%2257%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.3%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2257%22%20x2%3D%22120%22%20y2%3D%2278%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.3%22%2F%3E%3Ccircle%20cx%3D%2280%22%20cy%3D%2257%22%20r%3D%226%22%20fill%3D%22%23279587%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2278%22%20x2%3D%22120%22%20y2%3D%2236%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.3%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2278%22%20x2%3D%22120%22%20y2%3D%2257%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.3%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2278%22%20x2%3D%22120%22%20y2%3D%2278%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.3%22%2F%3E%3Ccircle%20cx%3D%2280%22%20cy%3D%2278%22%20r%3D%226%22%20fill%3D%22%23279587%22%2F%3E%3Ccircle%20cx%3D%22120%22%20cy%3D%2236%22%20r%3D%226%22%20fill%3D%22%23279587%22%2F%3E%3Ccircle%20cx%3D%22120%22%20cy%3D%2257%22%20r%3D%226%22%20fill%3D%22%23279587%22%2F%3E%3Ccircle%20cx%3D%22120%22%20cy%3D%2278%22%20r%3D%226%22%20fill%3D%22%23279587%22%2F%3E%3C%2Fsvg%3E)
### **Student**

Smaller, trainable modelConceptual illustration of relative model complexity.We have two options for training the student:

| Conventional training | Knowledge Distillation |
| --- | --- |
| Learn from dataset labels | Learn from teacher predictions, optionally alongside labels |
| Ground-truth supervision | Additional learned supervision |
| Learn the task independently | Exploit knowledge acquired by the teacher |

In classical KD, the teacher's weights are frozen. Only the student's weights are updated.

**We are not copying weights. We are learning behavior.**

### **A question to think about**

If the dataset already provides the correct answers, why would learning from another model's predictions offer any advantage?

This question leads directly to our next concept: **3.2 — Dark Knowledge**, the fundamental intuition behind KD.

---

## 5. User

Idk, cuz the teacher knows stuff?

---

## 6. ChatGPT

Exactly. But the important question is **what does the teacher know that the labels don't tell us?**

**Step 3/10 — Knowledge Distillation intuition**

### **3.2 — Dark Knowledge**

Suppose we are classifying an image of a cat.

**Dataset label**

Hard targetCat **100****%**

Dog **0****%**

Car **0****%**

**Teacher prediction**

Soft targetCat **55.00000000000001****%**

Dog **42****%**

Car **3****%**

This is the same example used in Dr. Aperstein's KD chapter, page 2.The dataset tells us that the image is a cat. That's all.

The teacher provides additional information:

- Cat is the most likely answer.
- Dog is a reasonable alternative.
- Car is a highly unlikely alternative.

The teacher has learned relationships between classes through its previous training.

This additional information, particularly the relative probabilities of incorrect classes, is called **Dark Knowledge**.

### **Connecting this to what we already learned**

Consider two students:

| Class | Teacher | Student A | Student B |
| --- | --- | --- | --- |
| Cat | 0.55 | 0.55 | 0.55 |
| Dog | 0.42 | 0.42 | 0.03 |
| Car | 0.03 | 0.03 | 0.42 |

**Question:**

Using what you learned about Cross-Entropy and KL divergence:

1. Which student has a lower Cross-Entropy loss against the hard label?
2. Which student has a lower KL divergence against the teacher?

Understanding the difference between these two answers is essentially understanding the fundamental idea behind KD.

---

## 7. User

סוללוץ ליתיום. טמפ שמירה

---

## 8. ChatGPT

**טמפרטורה מומלצת לאחסון סוללות ליתיום היא 15–25°C**, כאשר 20°C היא טמפרטורת יעד טובה.

- **סוללות נטענות (Li-ion)** – לאחסון ממושך מומלץ כ־50% טעינה.
- **סוללות חד־פעמיות** – בטמפרטורת החדר.
- יש לאחסן במקום יבש, מוצל והרחק ממקורות חום. [![Image](https://t0.gstatic.com/faviconV2?client=SOCIAL&type=FAVICON&fallback_opts=TYPE,SIZE,URL&url=https%3A%2F%2Fwww.apple.com&size=32&drop_404_icon=true)Apple](https://www.apple.com/batteries/maximizing-performance/?utm_source=chatgpt.com)

**באיזה סוג סוללות מדובר?** Li-ion, LiPo, LiFePO4 או ליתיום חד־פעמיות?

טווח הטמפרטורות המותר תלוי בסוג הסוללה, בדגם ובמשך האחסון.

---

## 9. User

KD, knowledge distillation.
In MSc advanced deep learning course i need to create a lecture about it, teaching it to the rest of the classmates.

General info for all groups (each teaching something else, ours is KD)

90 דק ברוטו 10 דקות הפסקה
צריך להסביר על הארכיטקטורה, אינטואיציה, אימון, לוג ולתת דוגמאות מהעולם האמיתי , להסביר את המתמטיקה, ולהסתכל על המצגות שלה כמבנה לדוגמא של מה צריך להיות כלול

Including loss etc.. teaching it, remember myself doesn't know it yet too

---

## 10. ChatGPT

# **Knowledge Distillation (KD) — MSc Advanced Deep Learning**

I suggest building this as a proper academic lecture, rather than simply a presentation reviewing a research paper. You need to understand KD sufficiently well to explain the intuition, derive the mathematics, explain the training process and answer technical questions from your classmates.

We should therefore treat this as two parallel objectives:

- **Learning KD yourself:** From first principles to advanced concepts and mathematical derivations.
- **Teaching KD:** Translating that understanding into an intuitive, technically rigorous 90-minute lecture.

The central research paper for the lecture should be *Distilling the Knowledge in a Neural Network* (Hinton, Vinyals and Dean, 2015), supplemented by later research and practical implementations.

## **1. Proposed lecture structure**

**90 minutes total — 80 minutes of teaching and a 10-minute break.**

00–08

Motivation and model compression

8 min08–18

Teacher–student architecture and intuition

10 min18–28

Logits, soft targets and temperature

10 min28–45

Mathematics, loss functions and gradients

17 min45–55

Break

10 min55–65

Training pipeline and PyTorch implementation

10 min65–75

Advanced distillation methods

10 min75–84

Real-world applications and experimental results

9 min84–90

Limitations, discussion and knowledge check

6 minApproximately 30–35 substantive slides, including diagrams, mathematical derivations, numerical examples and a practical experiment, would be a reasonable target.

This is a preliminary structure. I have not received your lecturer's presentations, so I cannot yet match her teaching structure or verify her specific expectations.

# **Part I — Learning Knowledge Distillation**

## **2. What is Knowledge Distillation?**

Knowledge Distillation is a training methodology in which one neural network, called the **Student**, learns from another model, called the **Teacher**.

The classical motivation is that a large neural network may perform extremely well but be impractical to deploy because of computational requirements, latency, memory consumption or energy consumption.

Instead of simply training a smaller network from scratch, we use the larger network to provide additional supervision.

![Image](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(237%2C%20237%2C%20237)%22%20viewBox%3D%220%200%20340%20198%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cline%20x1%3D%2216%22%20y1%3D%2257%22%20x2%3D%2248%22%20y2%3D%2243%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2216%22%20y1%3D%2257%22%20x2%3D%2248%22%20y2%3D%2265%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2216%22%20y1%3D%2257%22%20x2%3D%2248%22%20y2%3D%2287%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2216%22%20y1%3D%2257%22%20x2%3D%2248%22%20y2%3D%22109%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2216%22%20y1%3D%2257%22%20x2%3D%2248%22%20y2%3D%22131%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2216%22%20y1%3D%2257%22%20x2%3D%2248%22%20y2%3D%22153%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2216%22%20y1%3D%2281%22%20x2%3D%2248%22%20y2%3D%2243%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2216%22%20y1%3D%2281%22%20x2%3D%2248%22%20y2%3D%2265%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2216%22%20y1%3D%2281%22%20x2%3D%2248%22%20y2%3D%2287%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2216%22%20y1%3D%2281%22%20x2%3D%2248%22%20y2%3D%22109%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2216%22%20y1%3D%2281%22%20x2%3D%2248%22%20y2%3D%22131%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2216%22%20y1%3D%2281%22%20x2%3D%2248%22%20y2%3D%22153%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2216%22%20y1%3D%22105%22%20x2%3D%2248%22%20y2%3D%2243%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2216%22%20y1%3D%22105%22%20x2%3D%2248%22%20y2%3D%2265%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2216%22%20y1%3D%22105%22%20x2%3D%2248%22%20y2%3D%2287%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2216%22%20y1%3D%22105%22%20x2%3D%2248%22%20y2%3D%22109%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2216%22%20y1%3D%22105%22%20x2%3D%2248%22%20y2%3D%22131%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2216%22%20y1%3D%22105%22%20x2%3D%2248%22%20y2%3D%22153%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2216%22%20y1%3D%22129%22%20x2%3D%2248%22%20y2%3D%2243%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2216%22%20y1%3D%22129%22%20x2%3D%2248%22%20y2%3D%2265%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2216%22%20y1%3D%22129%22%20x2%3D%2248%22%20y2%3D%2287%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2216%22%20y1%3D%22129%22%20x2%3D%2248%22%20y2%3D%22109%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2216%22%20y1%3D%22129%22%20x2%3D%2248%22%20y2%3D%22131%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2216%22%20y1%3D%22129%22%20x2%3D%2248%22%20y2%3D%22153%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Ccircle%20cx%3D%2216%22%20cy%3D%2257%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2216%22%20cy%3D%2281%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2216%22%20cy%3D%22105%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2216%22%20cy%3D%22129%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%2243%22%20x2%3D%2280%22%20y2%3D%2243%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%2243%22%20x2%3D%2280%22%20y2%3D%2265%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%2243%22%20x2%3D%2280%22%20y2%3D%2287%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%2243%22%20x2%3D%2280%22%20y2%3D%22109%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%2243%22%20x2%3D%2280%22%20y2%3D%22131%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%2243%22%20x2%3D%2280%22%20y2%3D%22153%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%2265%22%20x2%3D%2280%22%20y2%3D%2243%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%2265%22%20x2%3D%2280%22%20y2%3D%2265%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%2265%22%20x2%3D%2280%22%20y2%3D%2287%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%2265%22%20x2%3D%2280%22%20y2%3D%22109%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%2265%22%20x2%3D%2280%22%20y2%3D%22131%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%2265%22%20x2%3D%2280%22%20y2%3D%22153%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%2287%22%20x2%3D%2280%22%20y2%3D%2243%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%2287%22%20x2%3D%2280%22%20y2%3D%2265%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%2287%22%20x2%3D%2280%22%20y2%3D%2287%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%2287%22%20x2%3D%2280%22%20y2%3D%22109%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%2287%22%20x2%3D%2280%22%20y2%3D%22131%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%2287%22%20x2%3D%2280%22%20y2%3D%22153%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%22109%22%20x2%3D%2280%22%20y2%3D%2243%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%22109%22%20x2%3D%2280%22%20y2%3D%2265%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%22109%22%20x2%3D%2280%22%20y2%3D%2287%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%22109%22%20x2%3D%2280%22%20y2%3D%22109%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%22109%22%20x2%3D%2280%22%20y2%3D%22131%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%22109%22%20x2%3D%2280%22%20y2%3D%22153%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%22131%22%20x2%3D%2280%22%20y2%3D%2243%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%22131%22%20x2%3D%2280%22%20y2%3D%2265%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%22131%22%20x2%3D%2280%22%20y2%3D%2287%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%22131%22%20x2%3D%2280%22%20y2%3D%22109%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%22131%22%20x2%3D%2280%22%20y2%3D%22131%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%22131%22%20x2%3D%2280%22%20y2%3D%22153%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%22153%22%20x2%3D%2280%22%20y2%3D%2243%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%22153%22%20x2%3D%2280%22%20y2%3D%2265%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%22153%22%20x2%3D%2280%22%20y2%3D%2287%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%22153%22%20x2%3D%2280%22%20y2%3D%22109%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%22153%22%20x2%3D%2280%22%20y2%3D%22131%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%22153%22%20x2%3D%2280%22%20y2%3D%22153%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Ccircle%20cx%3D%2248%22%20cy%3D%2243%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2248%22%20cy%3D%2265%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2248%22%20cy%3D%2287%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2248%22%20cy%3D%22109%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2248%22%20cy%3D%22131%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2248%22%20cy%3D%22153%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2243%22%20x2%3D%22112%22%20y2%3D%2243%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2243%22%20x2%3D%22112%22%20y2%3D%2265%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2243%22%20x2%3D%22112%22%20y2%3D%2287%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2243%22%20x2%3D%22112%22%20y2%3D%22109%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2243%22%20x2%3D%22112%22%20y2%3D%22131%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2243%22%20x2%3D%22112%22%20y2%3D%22153%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2265%22%20x2%3D%22112%22%20y2%3D%2243%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2265%22%20x2%3D%22112%22%20y2%3D%2265%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2265%22%20x2%3D%22112%22%20y2%3D%2287%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2265%22%20x2%3D%22112%22%20y2%3D%22109%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2265%22%20x2%3D%22112%22%20y2%3D%22131%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2265%22%20x2%3D%22112%22%20y2%3D%22153%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2287%22%20x2%3D%22112%22%20y2%3D%2243%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2287%22%20x2%3D%22112%22%20y2%3D%2265%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2287%22%20x2%3D%22112%22%20y2%3D%2287%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2287%22%20x2%3D%22112%22%20y2%3D%22109%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2287%22%20x2%3D%22112%22%20y2%3D%22131%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%2287%22%20x2%3D%22112%22%20y2%3D%22153%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%22109%22%20x2%3D%22112%22%20y2%3D%2243%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%22109%22%20x2%3D%22112%22%20y2%3D%2265%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%22109%22%20x2%3D%22112%22%20y2%3D%2287%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%22109%22%20x2%3D%22112%22%20y2%3D%22109%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%22109%22%20x2%3D%22112%22%20y2%3D%22131%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%22109%22%20x2%3D%22112%22%20y2%3D%22153%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%22131%22%20x2%3D%22112%22%20y2%3D%2243%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%22131%22%20x2%3D%22112%22%20y2%3D%2265%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%22131%22%20x2%3D%22112%22%20y2%3D%2287%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%22131%22%20x2%3D%22112%22%20y2%3D%22109%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%22131%22%20x2%3D%22112%22%20y2%3D%22131%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%22131%22%20x2%3D%22112%22%20y2%3D%22153%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%22153%22%20x2%3D%22112%22%20y2%3D%2243%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%22153%22%20x2%3D%22112%22%20y2%3D%2265%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%22153%22%20x2%3D%22112%22%20y2%3D%2287%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%22153%22%20x2%3D%22112%22%20y2%3D%22109%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%22153%22%20x2%3D%22112%22%20y2%3D%22131%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%22153%22%20x2%3D%22112%22%20y2%3D%22153%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Ccircle%20cx%3D%2280%22%20cy%3D%2243%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2280%22%20cy%3D%2265%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2280%22%20cy%3D%2287%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2280%22%20cy%3D%22109%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2280%22%20cy%3D%22131%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2280%22%20cy%3D%22153%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Cline%20x1%3D%22112%22%20y1%3D%2243%22%20x2%3D%22144%22%20y2%3D%2257%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%22112%22%20y1%3D%2243%22%20x2%3D%22144%22%20y2%3D%2287%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%22112%22%20y1%3D%2243%22%20x2%3D%22144%22%20y2%3D%22117%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%22112%22%20y1%3D%2243%22%20x2%3D%22144%22%20y2%3D%22147%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%22112%22%20y1%3D%2265%22%20x2%3D%22144%22%20y2%3D%2257%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%22112%22%20y1%3D%2265%22%20x2%3D%22144%22%20y2%3D%2287%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%22112%22%20y1%3D%2265%22%20x2%3D%22144%22%20y2%3D%22117%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%22112%22%20y1%3D%2265%22%20x2%3D%22144%22%20y2%3D%22147%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%22112%22%20y1%3D%2287%22%20x2%3D%22144%22%20y2%3D%2257%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%22112%22%20y1%3D%2287%22%20x2%3D%22144%22%20y2%3D%2287%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%22112%22%20y1%3D%2287%22%20x2%3D%22144%22%20y2%3D%22117%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%22112%22%20y1%3D%2287%22%20x2%3D%22144%22%20y2%3D%22147%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%22112%22%20y1%3D%22109%22%20x2%3D%22144%22%20y2%3D%2257%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%22112%22%20y1%3D%22109%22%20x2%3D%22144%22%20y2%3D%2287%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%22112%22%20y1%3D%22109%22%20x2%3D%22144%22%20y2%3D%22117%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%22112%22%20y1%3D%22109%22%20x2%3D%22144%22%20y2%3D%22147%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%22112%22%20y1%3D%22131%22%20x2%3D%22144%22%20y2%3D%2257%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%22112%22%20y1%3D%22131%22%20x2%3D%22144%22%20y2%3D%2287%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%22112%22%20y1%3D%22131%22%20x2%3D%22144%22%20y2%3D%22117%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%22112%22%20y1%3D%22131%22%20x2%3D%22144%22%20y2%3D%22147%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%22112%22%20y1%3D%22153%22%20x2%3D%22144%22%20y2%3D%2257%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%22112%22%20y1%3D%22153%22%20x2%3D%22144%22%20y2%3D%2287%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%22112%22%20y1%3D%22153%22%20x2%3D%22144%22%20y2%3D%22117%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Cline%20x1%3D%22112%22%20y1%3D%22153%22%20x2%3D%22144%22%20y2%3D%22147%22%20stroke%3D%22%237398bd%22%20stroke-opacity%3D%22.22%22%20stroke-width%3D%22.8%22%2F%3E%3Ccircle%20cx%3D%22112%22%20cy%3D%2243%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%22112%22%20cy%3D%2265%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%22112%22%20cy%3D%2287%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%22112%22%20cy%3D%22109%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%22112%22%20cy%3D%22131%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%22112%22%20cy%3D%22153%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%22144%22%20cy%3D%2257%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%22144%22%20cy%3D%2287%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%22144%22%20cy%3D%22117%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%22144%22%20cy%3D%22147%22%20r%3D%225.4%22%20fill%3D%22%237398bd%22%20stroke%3D%22%23376798%22%20stroke-width%3D%221%22%2F%3E%3Ctext%20x%3D%2280%22%20y%3D%2215%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3ETeacher%3C%2Ftext%3E%3Ctext%20x%3D%2280%22%20y%3D%2229%22%20font-size%3D%229%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%20opacity%3D%22.7%22%3ELarge%20model%3C%2Ftext%3E%3Cpath%20d%3D%22M160%2096%20H208%22%20stroke%3D%22%2382909d%22%20stroke-width%3D%222%22%20stroke-dasharray%3D%224%203%22%2F%3E%3Cpath%20d%3D%22M201%2091%20L209%2096%20L201%20101%22%20fill%3D%22none%22%20stroke%3D%22%2382909d%22%20stroke-width%3D%222%22%2F%3E%3Ctext%20x%3D%22184%22%20y%3D%2280%22%20font-size%3D%229%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3EKnowledge%3C%2Ftext%3E%3Cline%20x1%3D%22222%22%20y1%3D%2266%22%20x2%3D%22267%22%20y2%3D%2276%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.4%22%2F%3E%3Cline%20x1%3D%22222%22%20y1%3D%2266%22%20x2%3D%22267%22%20y2%3D%22116%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.4%22%2F%3E%3Cline%20x1%3D%22222%22%20y1%3D%2296%22%20x2%3D%22267%22%20y2%3D%2276%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.4%22%2F%3E%3Cline%20x1%3D%22222%22%20y1%3D%2296%22%20x2%3D%22267%22%20y2%3D%22116%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.4%22%2F%3E%3Cline%20x1%3D%22222%22%20y1%3D%22126%22%20x2%3D%22267%22%20y2%3D%2276%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.4%22%2F%3E%3Cline%20x1%3D%22222%22%20y1%3D%22126%22%20x2%3D%22267%22%20y2%3D%22116%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.4%22%2F%3E%3Ccircle%20cx%3D%22222%22%20cy%3D%2266%22%20r%3D%226%22%20fill%3D%22%2362b8a6%22%20stroke%3D%22%23278b7b%22%2F%3E%3Ccircle%20cx%3D%22222%22%20cy%3D%2296%22%20r%3D%226%22%20fill%3D%22%2362b8a6%22%20stroke%3D%22%23278b7b%22%2F%3E%3Ccircle%20cx%3D%22222%22%20cy%3D%22126%22%20r%3D%226%22%20fill%3D%22%2362b8a6%22%20stroke%3D%22%23278b7b%22%2F%3E%3Cline%20x1%3D%22267%22%20y1%3D%2276%22%20x2%3D%22312%22%20y2%3D%2266%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.4%22%2F%3E%3Cline%20x1%3D%22267%22%20y1%3D%2276%22%20x2%3D%22312%22%20y2%3D%2296%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.4%22%2F%3E%3Cline%20x1%3D%22267%22%20y1%3D%2276%22%20x2%3D%22312%22%20y2%3D%22126%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.4%22%2F%3E%3Cline%20x1%3D%22267%22%20y1%3D%22116%22%20x2%3D%22312%22%20y2%3D%2266%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.4%22%2F%3E%3Cline%20x1%3D%22267%22%20y1%3D%22116%22%20x2%3D%22312%22%20y2%3D%2296%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.4%22%2F%3E%3Cline%20x1%3D%22267%22%20y1%3D%22116%22%20x2%3D%22312%22%20y2%3D%22126%22%20stroke%3D%22%23279587%22%20stroke-opacity%3D%22.4%22%2F%3E%3Ccircle%20cx%3D%22267%22%20cy%3D%2276%22%20r%3D%226%22%20fill%3D%22%2362b8a6%22%20stroke%3D%22%23278b7b%22%2F%3E%3Ccircle%20cx%3D%22267%22%20cy%3D%22116%22%20r%3D%226%22%20fill%3D%22%2362b8a6%22%20stroke%3D%22%23278b7b%22%2F%3E%3Ccircle%20cx%3D%22312%22%20cy%3D%2266%22%20r%3D%226%22%20fill%3D%22%2362b8a6%22%20stroke%3D%22%23278b7b%22%2F%3E%3Ccircle%20cx%3D%22312%22%20cy%3D%2296%22%20r%3D%226%22%20fill%3D%22%2362b8a6%22%20stroke%3D%22%23278b7b%22%2F%3E%3Ccircle%20cx%3D%22312%22%20cy%3D%22126%22%20r%3D%226%22%20fill%3D%22%2362b8a6%22%20stroke%3D%22%23278b7b%22%2F%3E%3Ctext%20x%3D%22267%22%20y%3D%2215%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3EStudent%3C%2Ftext%3E%3Ctext%20x%3D%22267%22%20y%3D%2229%22%20font-size%3D%229%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%20opacity%3D%22.7%22%3ECompact%20model%3C%2Ftext%3E%3Ctext%20x%3D%2280%22%20y%3D%22176%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3EAvailable%20during%20training%3C%2Ftext%3E%3Ctext%20x%3D%22267%22%20y%3D%22176%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3EDeployed%20for%20inference%3C%2Ftext%3E%3C%2Fsvg%3E)Conceptual illustration of classical teacher–student distillation. The network architectures can be different.
| Teacher | Student |
| --- | --- |
| Typically larger | Typically smaller |
| Usually pretrained | Trained using additional supervision |
| Often more computationally expensive | Designed for efficient inference |
| Provides learned information | Attempts to reproduce useful teacher behavior |
| Typically frozen during classical KD | Weights updated by backpropagation |

**KD is not a specific neural network architecture.** It is a method of training neural networks. It can be applied to CNNs, Transformers, MLPs, language models and many other architectures.

Nor does it inherently require the student to be smaller. Model compression is the classical application, but not the only one.

## **3. The intuition — why does it work?**

Imagine we are training an image classifier to recognize five classes.

The input image contains a cat.

**Traditional training**

Ground-truth labelCat

100%

Tiger

0%

Dog

0%

Car

0%

Airplane

0%

**Knowledge Distillation**

Illustrative teacher predictionCat

80%

Tiger

14%

Dog

5%

Car

0.7%

Airplane

0.3%

In traditional supervised learning, the ground-truth label tells the network that the image is a cat. All the incorrect classes have identical target probabilities of zero.

The teacher, however, provides additional information:

- A cat resembles a tiger more than an airplane.
- A dog is a more plausible mistake than a car.
- Some incorrect predictions are more reasonable than others.

These sample-specific relationships between classes are often referred to as **Dark Knowledge**.

The student is therefore learning not only what the correct answer is, but also aspects of the teacher's learned decision function.

This is the fundamental intuition behind classical KD.

## **4. Logits, Softmax and Temperature**

Before understanding the KD loss function, you need to understand these three concepts and their relationship.

### **4.1 Logits**

Logits are the raw numerical outputs of a neural network before applying Softmax.

For a three-class classification problem, suppose the teacher produces:

zt=[4,2,0]z_t=[4,2,0]These values are not yet probabilities. To convert them into a probability distribution, we apply Softmax.

### **4.2 Softmax**

pi=ezi∑j=1Cezjp_i=\frac{e^{z_i}}{\sum_{j=1}^{C}e^{z_j}}Where ziz_i is the logit for class ii, and CC is the number of classes.

Applying Softmax to our example:

Softmax⁡([4,2,0])≈[0.867,0.117,0.016]\operatorname{Softmax}([4,2,0])
\approx[0.867,0.117,0.016]The problem is that a highly confident teacher may produce probabilities that are almost indistinguishable from one-hot labels. This reduces the usefulness of the additional supervision.

### **4.3 Temperature**

Hinton introduces a hyperparameter called **Temperature**, denoted by TT.

pi(T)=ezi/T∑j=1Cezj/T\boxed{p_i^{(T)}=
\frac{e^{z_i/T}}{\sum_{j=1}^{C}e^{z_j/T}}}Increasing the temperature produces a softer probability distribution, exposing more of the relative differences between classes. ![Image](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv+1

### **Interactive temperature demonstration**

Fixed teacher logits: [4, 2, 0]Temperature (T)
# **1.0**

0.52510![Image](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(237%2C%20237%2C%20237)%22%20viewBox%3D%220%200%20320%20185%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cline%20x1%3D%2235%22%20x2%3D%22310%22%20y1%3D%22145%22%20y2%3D%22145%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2228%22%20y%3D%22149%22%20font-size%3D%229%22%20fill%3D%22currentColor%22%20text-anchor%3D%22end%22%3E0%25%3C%2Ftext%3E%3Cline%20x1%3D%2235%22%20x2%3D%22310%22%20y1%3D%22113.75%22%20y2%3D%22113.75%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2228%22%20y%3D%22117.75%22%20font-size%3D%229%22%20fill%3D%22currentColor%22%20text-anchor%3D%22end%22%3E25%25%3C%2Ftext%3E%3Cline%20x1%3D%2235%22%20x2%3D%22310%22%20y1%3D%2282.5%22%20y2%3D%2282.5%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2228%22%20y%3D%2286.5%22%20font-size%3D%229%22%20fill%3D%22currentColor%22%20text-anchor%3D%22end%22%3E50%25%3C%2Ftext%3E%3Cline%20x1%3D%2235%22%20x2%3D%22310%22%20y1%3D%2251.25%22%20y2%3D%2251.25%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2228%22%20y%3D%2255.25%22%20font-size%3D%229%22%20fill%3D%22currentColor%22%20text-anchor%3D%22end%22%3E75%25%3C%2Ftext%3E%3Cline%20x1%3D%2235%22%20x2%3D%22310%22%20y1%3D%2220%22%20y2%3D%2220%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2228%22%20y%3D%2224%22%20font-size%3D%229%22%20fill%3D%22currentColor%22%20text-anchor%3D%22end%22%3E100%25%3C%2Ftext%3E%3Crect%20x%3D%2257%22%20y%3D%2236.648333475333146%22%20width%3D%2252%22%20height%3D%22108.35166652466685%22%20fill%3D%22%23477DAF%22%20rx%3D%223%22%2F%3E%3Ctext%20x%3D%2283%22%20y%3D%2229.648333475333146%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%20font-weight%3D%22bold%22%3E86.7%25%3C%2Ftext%3E%3Ctext%20x%3D%2283%22%20y%3D%22162%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ECat%3C%2Ftext%3E%3Ctext%20x%3D%2283%22%20y%3D%22176%22%20font-size%3D%229%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.6%22%3ELogit%3A%204%3C%2Ftext%3E%3Crect%20x%3D%22147%22%20y%3D%22130.3361965217252%22%20width%3D%2252%22%20height%3D%2214.663803478274795%22%20fill%3D%22%23279587%22%20rx%3D%223%22%2F%3E%3Ctext%20x%3D%22173%22%20y%3D%22123.3361965217252%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%20font-weight%3D%22bold%22%3E11.7%25%3C%2Ftext%3E%3Ctext%20x%3D%22173%22%20y%3D%22162%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EDog%3C%2Ftext%3E%3Ctext%20x%3D%22173%22%20y%3D%22176%22%20font-size%3D%229%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.6%22%3ELogit%3A%202%3C%2Ftext%3E%3Crect%20x%3D%22237%22%20y%3D%22143.01547000294164%22%20width%3D%2252%22%20height%3D%221.9845299970583457%22%20fill%3D%22%238496ae%22%20rx%3D%223%22%2F%3E%3Ctext%20x%3D%22263%22%20y%3D%22136.01547000294164%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%20font-weight%3D%22bold%22%3E1.6%25%3C%2Ftext%3E%3Ctext%20x%3D%22263%22%20y%3D%22162%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ECar%3C%2Ftext%3E%3Ctext%20x%3D%22263%22%20y%3D%22176%22%20font-size%3D%229%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.6%22%3ELogit%3A%200%3C%2Ftext%3E%3C%2Fsvg%3E)Maximum probability
## **86.7****%**

Entropy (nats)
## **0.441**

| Temperature | Cat | Dog | Car |
| --- | --- | --- | --- |
| 1 | 86.7% | 11.7% | 1.6% |
| 2 | 66.5% | 24.5% | 9.0% |
| 4 | 50.6% | 30.7% | 18.6% |
| ∞\infty (limit) | 33.3% | 33.3% | 33.3% |

Temperature changes the distribution without changing the ordering of the logits. A higher temperature is not necessarily better; its value must be tuned.

## **5. Mathematics — the Knowledge Distillation loss**

This should be the most important technical section of your lecture.

### **5.1 Traditional classification loss**

Without KD, we usually train a multiclass classifier using **Cross-Entropy Loss**.

LCE=−∑i=1Cyilog⁡(ps,i)\mathcal L_{\text{CE}}=
-\sum_{i=1}^{C}y_i\log(p_{s,i})Where:

- yiy_i — ground-truth target.
- ps,ip_{s,i} — student probability for class ii.
- CC — number of classes.

For a one-hot label:

y=[1,0,0]y=[1,0,0]And a student prediction:

ps=[0.7,0.2,0.1]p_s=[0.7,0.2,0.1]The loss is:

LCE=−ln⁡(0.7)≈0.357\mathcal L_{\text{CE}}=-\ln(0.7)\approx0.357
### **5.2 Distillation loss — KL Divergence**

We now want the student to match the teacher's entire probability distribution.

For this, we can use **Kullback–Leibler Divergence**:

DKL(P∥Q)=∑i=1CPilog⁡(PiQi)\boxed{
D_{\text{KL}}(P\parallel Q)=
\sum_{i=1}^{C}P_i\log\left(\frac{P_i}{Q_i}\right)
}In KD:

Lsoft=DKL(pt(T)∥ps(T))\mathcal L_{\text{soft}}=
D_{\text{KL}}\left(p_t^{(T)}\parallel p_s^{(T)}\right)KL divergence is nonnegative and equals zero when the two distributions are identical. It is asymmetric, so the order of the teacher and student distributions matters.

The connection between KL divergence and Cross-Entropy is also important for an MSc lecture:

DKL(P∥Q)=H(P,Q)−H(P)D_{\text{KL}}(P\parallel Q)=H(P,Q)-H(P)Because the teacher is frozen, its entropy is constant with respect to the student parameters. Therefore, minimizing KL divergence and minimizing Cross-Entropy against the teacher's soft targets produce the same student gradients.

### **5.3 Combining the losses**

The classical KD objective can be written as:

Combined Knowledge Distillation LossL=(1−α)LCE+αT2Lsoft\boxed{\mathcal L=(1-\alpha)\mathcal L_{\text{CE}}+\alpha T^2\mathcal L_{\text{soft}}}**Hard-target loss**

LCE=H(y,ps(1))\mathcal L_{\text{CE}}=H(y,p_s^{(1)})Learn from the ground truth.**Soft-target loss**

Lsoft=DKL(pt(T)∥ps(T))\mathcal L_{\text{soft}}=D_{\text{KL}}(p_t^{(T)}\parallel p_s^{(T)})Learn from the teacher.α controls the relative weighting of the objectives. T controls the softness of the probability distributions.

With this definition of α\alpha:

| Alpha | Meaning |
| --- | --- |
| 0 | Traditional supervised training |
| 0.25 | Greater weight on ground truth |
| 0.5 | Equal objective coefficients before temperature scaling |
| 0.75 | Greater weight on distillation |
| 1 | Learn exclusively from the teacher's distribution |

Different papers sometimes reverse the definition of alpha. We should use one consistent convention throughout the lecture.

### **5.4 Why multiply by **T2T^2**?**

This is an important advanced mathematical question. You should be able to explain it, not simply present the equation.

The gradient of the unscaled soft loss with respect to a student logit is:

∂Lsoft∂zs,i=1T(ps,i(T)−pt,i(T))\frac{\partial\mathcal L_{\text{soft}}}
{\partial z_{s,i}}
=\frac{1}{T}(p_{s,i}^{(T)}-p_{t,i}^{(T)})At sufficiently high temperatures, using a first-order Taylor approximation:

ezi/T≈1+ziTe^{z_i/T}\approx1+\frac{z_i}{T}For separately centered teacher and student logits:

pi(T)≈1C+ziCTp_i^{(T)}\approx\frac{1}{C}
+\frac{z_i}{CT}Substituting into the gradient:

∂Lsoft∂zs,i≈zs,i−zt,iCT2\frac{\partial\mathcal L_{\text{soft}}}
{\partial z_{s,i}}
\approx
\frac{z_{s,i}-z_{t,i}}{CT^2}Therefore:

Gradient magnitude∼1T2\text{Gradient magnitude}\sim\frac{1}{T^2}Multiplying the soft loss by T2T^2 compensates for this approximate reduction in gradient magnitude at high temperatures, making the balance between the two objectives less sensitive to temperature changes.

This derivation appears in Section 2.1 of Hinton's original paper and also establishes the connection between high-temperature distillation and centered logit matching. ![Image](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv

## **6. Training architecture and pipeline**

![Image](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(237%2C%20237%2C%20237)%22%20viewBox%3D%220%200%20350%20335%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cdefs%3E%3Cmarker%20id%3D%22kda%22%20markerWidth%3D%226%22%20markerHeight%3D%226%22%20refX%3D%225%22%20refY%3D%223%22%20orient%3D%22auto%22%3E%3Cpath%20d%3D%22M0%200%20L6%203%20L0%206Z%22%20fill%3D%22%2382909d%22%2F%3E%3C%2Fmarker%3E%3Cmarker%20id%3D%22kdb%22%20markerWidth%3D%226%22%20markerHeight%3D%226%22%20refX%3D%225%22%20refY%3D%223%22%20orient%3D%22auto%22%3E%3Cpath%20d%3D%22M0%200%20L6%203%20L0%206Z%22%20fill%3D%22%23279587%22%2F%3E%3C%2Fmarker%3E%3C%2Fdefs%3E%3Crect%20x%3D%22125%22%20y%3D%228%22%20width%3D%22100%22%20height%3D%2233%22%20rx%3D%226%22%20fill%3D%22%238496ae%22%20fill-opacity%3D%22.14%22%20stroke%3D%22%238496ae%22%2F%3E%3Ctext%20x%3D%22175%22%20y%3D%2228%22%20fill%3D%22currentColor%22%20font-size%3D%2212%22%20text-anchor%3D%22middle%22%3EInput%20x%3C%2Ftext%3E%3Cg%20stroke%3D%22%2382909d%22%20stroke-width%3D%221.3%22%20fill%3D%22none%22%20marker-end%3D%22url(%23kda)%22%3E%3Cpath%20d%3D%22M175%2041%20V52%20H81%20V65%22%2F%3E%3Cpath%20d%3D%22M175%2052%20H267%20V65%22%2F%3E%3Cpath%20d%3D%22M81%20107%20V121%22%2F%3E%3Cpath%20d%3D%22M267%20107%20V121%22%2F%3E%3Cpath%20d%3D%22M81%20150%20V164%22%2F%3E%3Cpath%20d%3D%22M267%20150%20V164%22%2F%3E%3Cpath%20d%3D%22M81%20195%20V207%20H139%20V221%22%2F%3E%3Cpath%20d%3D%22M267%20195%20V207%20H139%20V221%22%2F%3E%3Cpath%20d%3D%22M310%20136%20H335%20V239%20H320%22%2F%3E%3Cpath%20d%3D%22M139%20255%20V266%20H175%20V280%22%2F%3E%3Cpath%20d%3D%22M266%20255%20V266%20H175%20V280%22%2F%3E%3Cpath%20d%3D%22M266%20213%20V220%22%2F%3E%3C%2Fg%3E%3Crect%20x%3D%2221%22%20y%3D%2266%22%20width%3D%22120%22%20height%3D%2241%22%20rx%3D%226%22%20fill%3D%22%23477DAF%22%20fill-opacity%3D%22.13%22%20stroke%3D%22%23477DAF%22%2F%3E%3Ctext%20x%3D%2281%22%20y%3D%2282%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3ETeacher%3C%2Ftext%3E%3Ctext%20x%3D%2281%22%20y%3D%2297%22%20font-size%3D%2210%22%20fill%3D%22%23477DAF%22%20text-anchor%3D%22middle%22%3EFrozen%20weights%3C%2Ftext%3E%3Crect%20x%3D%22207%22%20y%3D%2266%22%20width%3D%22120%22%20height%3D%2241%22%20rx%3D%226%22%20fill%3D%22%23279587%22%20fill-opacity%3D%22.13%22%20stroke%3D%22%23279587%22%2F%3E%3Ctext%20x%3D%22267%22%20y%3D%2282%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3EStudent%3C%2Ftext%3E%3Ctext%20x%3D%22267%22%20y%3D%2297%22%20font-size%3D%2210%22%20fill%3D%22%23279587%22%20text-anchor%3D%22middle%22%3ETrainable%20weights%3C%2Ftext%3E%3Crect%20x%3D%2238%22%20y%3D%22122%22%20width%3D%2286%22%20height%3D%2228%22%20rx%3D%225%22%20fill%3D%22%238496ae%22%20fill-opacity%3D%22.1%22%20stroke%3D%22%238496ae%22%2F%3E%3Crect%20x%3D%22224%22%20y%3D%22122%22%20width%3D%2286%22%20height%3D%2228%22%20rx%3D%225%22%20fill%3D%22%238496ae%22%20fill-opacity%3D%22.1%22%20stroke%3D%22%238496ae%22%2F%3E%3Ctext%20x%3D%2281%22%20y%3D%22140%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3ETeacher%20logits%3C%2Ftext%3E%3Ctext%20x%3D%22267%22%20y%3D%22140%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3EStudent%20logits%3C%2Ftext%3E%3Crect%20x%3D%2221%22%20y%3D%22165%22%20width%3D%22120%22%20height%3D%2230%22%20rx%3D%225%22%20fill%3D%22%238496ae%22%20fill-opacity%3D%22.1%22%20stroke%3D%22%238496ae%22%2F%3E%3Crect%20x%3D%22207%22%20y%3D%22165%22%20width%3D%22120%22%20height%3D%2230%22%20rx%3D%225%22%20fill%3D%22%238496ae%22%20fill-opacity%3D%22.1%22%20stroke%3D%22%238496ae%22%2F%3E%3Ctext%20x%3D%2281%22%20y%3D%22183%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ESoftmax(z%E2%82%9C%20%2F%20T)%3C%2Ftext%3E%3Ctext%20x%3D%22267%22%20y%3D%22183%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ESoftmax(z%E2%82%9B%20%2F%20T)%3C%2Ftext%3E%3Ctext%20x%3D%22266%22%20y%3D%22213%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%3ETrue%20label%20y%3C%2Ftext%3E%3Crect%20x%3D%2278%22%20y%3D%22222%22%20width%3D%22122%22%20height%3D%2233%22%20rx%3D%225%22%20fill%3D%22%23477DAF%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%23477DAF%22%2F%3E%3Ctext%20x%3D%22139%22%20y%3D%22235%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3ESoft%20loss%3C%2Ftext%3E%3Ctext%20x%3D%22139%22%20y%3D%22247%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3EKL%20Divergence%3C%2Ftext%3E%3Crect%20x%3D%22212%22%20y%3D%22222%22%20width%3D%22108%22%20height%3D%2233%22%20rx%3D%225%22%20fill%3D%22%23477DAF%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%23477DAF%22%2F%3E%3Ctext%20x%3D%22266%22%20y%3D%22235%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3EHard%20loss%3C%2Ftext%3E%3Ctext%20x%3D%22266%22%20y%3D%22247%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3ECross-Entropy%3C%2Ftext%3E%3Crect%20x%3D%22100%22%20y%3D%22281%22%20width%3D%22150%22%20height%3D%2235%22%20rx%3D%226%22%20fill%3D%22%23279587%22%20fill-opacity%3D%22.14%22%20stroke%3D%22%23279587%22%2F%3E%3Ctext%20x%3D%22175%22%20y%3D%22303%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ECombined%20loss%3C%2Ftext%3E%3Cpath%20d%3D%22M100%20298%20H8%20V58%20H220%20V66%22%20fill%3D%22none%22%20stroke%3D%22%23279587%22%20stroke-width%3D%221.5%22%20stroke-dasharray%3D%225%203%22%20marker-end%3D%22url(%23kdb)%22%2F%3E%3Ctext%20x%3D%2216%22%20y%3D%22327%22%20font-size%3D%2210%22%20fill%3D%22%23279587%22%3EBackpropagation%3A%20student%20only%3C%2Ftext%3E%3C%2Fsvg%3E)The classical offline training algorithm is:

1. Train the teacher model.
2. Freeze the teacher's parameters.
3. Initialize the student model.
4. Forward the same input through both models.
5. Compute the teacher and student logits.
6. Compute both loss terms.
7. Perform backpropagation through the student.
8. Update the student parameters.
9. Repeat until convergence.
10. Deploy the student without the teacher.

The teacher and student can have completely different internal architectures. However, for classical output-based KD, their output distributions must correspond to the same classes. The earlier conceptual network illustration represents relative model size, not exact output dimensions.

### **PyTorch implementation**

The core implementation is relatively straightforward once you understand the mathematics.

Python

```
import torch
import torch.nn.functional as F

T = 4.0
alpha = 0.5

teacher.eval()
student.train()

for inputs, labels in train_loader:

    optimizer.zero_grad()

    # Teacher forward pass
    with torch.no_grad():
        teacher_logits = teacher(inputs)

    # Student forward pass
    student_logits = student(inputs)

    # Hard-target loss
    hard_loss = F.cross_entropy(
        student_logits, labels
    )

    # Teacher soft targets
    teacher_probs = F.softmax(
        teacher_logits / T, dim=-1
    )

    # Student log-probabilities
    student_log_probs = F.log_softmax(
        student_logits / T, dim=-1
    )

    # Soft-target loss
    soft_loss = F.kl_div(
        student_log_probs,
        teacher_probs,
        reduction="batchmean"
    ) * T**2

    # Combined loss
    loss = (
        (1 - alpha) * hard_loss
        + alpha * soft_loss
    )

    loss.backward()
    optimizer.step()
```

This is an illustrative training loop, not a complete or independently tested notebook. The optimizer must contain only student parameters, and the data and models must be initialized separately. The official PyTorch tutorial provides a complete implementation. ![Image](https://www.google.com/s2/favicons?domain=https://docs.pytorch.org&sz=32)PyTorch Tutorials 2.15.0+cu132 documentation

# **Part II — Advanced Knowledge Distillation**

## **7. Types of Knowledge Distillation**

There are three major categories based on **what information is being transferred**.

**Response-based KD**

![Image](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(237%2C%20237%2C%20237)%22%20viewBox%3D%220%200%20320%2088%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Ctext%20x%3D%225%22%20y%3D%2222%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3ETeacher%3C%2Ftext%3E%3Crect%20x%3D%2270%22%20y%3D%225%22%20width%3D%2243%22%20height%3D%2228%22%20rx%3D%224%22%20fill%3D%22%238496ae%22%20fill-opacity%3D%220.18%22%20stroke%3D%22%238496ae%22%2F%3E%3Cpath%20d%3D%22M113%2019%20h19%22%20stroke%3D%22%238496ae%22%20stroke-width%3D%221.4%22%2F%3E%3Crect%20x%3D%22133%22%20y%3D%225%22%20width%3D%2243%22%20height%3D%2228%22%20rx%3D%224%22%20fill%3D%22%238496ae%22%20fill-opacity%3D%220.18%22%20stroke%3D%22%238496ae%22%2F%3E%3Cpath%20d%3D%22M176%2019%20h19%22%20stroke%3D%22%238496ae%22%20stroke-width%3D%221.4%22%2F%3E%3Crect%20x%3D%22196%22%20y%3D%225%22%20width%3D%2243%22%20height%3D%2228%22%20rx%3D%224%22%20fill%3D%22%238496ae%22%20fill-opacity%3D%220.18%22%20stroke%3D%22%238496ae%22%2F%3E%3Cpath%20d%3D%22M239%2019%20h19%22%20stroke%3D%22%238496ae%22%20stroke-width%3D%221.4%22%2F%3E%3Crect%20x%3D%22259%22%20y%3D%225%22%20width%3D%2243%22%20height%3D%2228%22%20rx%3D%224%22%20fill%3D%22%23279587%22%20fill-opacity%3D%220.7%22%20stroke%3D%22%23279587%22%2F%3E%3Ctext%20x%3D%225%22%20y%3D%2271%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3EStudent%3C%2Ftext%3E%3Crect%20x%3D%2270%22%20y%3D%2254%22%20width%3D%2243%22%20height%3D%2228%22%20rx%3D%224%22%20fill%3D%22%238496ae%22%20fill-opacity%3D%220.18%22%20stroke%3D%22%238496ae%22%2F%3E%3Cpath%20d%3D%22M113%2068%20h19%22%20stroke%3D%22%238496ae%22%20stroke-width%3D%221.4%22%2F%3E%3Crect%20x%3D%22133%22%20y%3D%2254%22%20width%3D%2243%22%20height%3D%2228%22%20rx%3D%224%22%20fill%3D%22%238496ae%22%20fill-opacity%3D%220.18%22%20stroke%3D%22%238496ae%22%2F%3E%3Cpath%20d%3D%22M176%2068%20h19%22%20stroke%3D%22%238496ae%22%20stroke-width%3D%221.4%22%2F%3E%3Crect%20x%3D%22196%22%20y%3D%2254%22%20width%3D%2243%22%20height%3D%2228%22%20rx%3D%224%22%20fill%3D%22%238496ae%22%20fill-opacity%3D%220.18%22%20stroke%3D%22%238496ae%22%2F%3E%3Cpath%20d%3D%22M239%2068%20h19%22%20stroke%3D%22%238496ae%22%20stroke-width%3D%221.4%22%2F%3E%3Crect%20x%3D%22259%22%20y%3D%2254%22%20width%3D%2243%22%20height%3D%2228%22%20rx%3D%224%22%20fill%3D%22%23279587%22%20fill-opacity%3D%220.7%22%20stroke%3D%22%23279587%22%2F%3E%3Cpath%20d%3D%22M280%2033%20V54%22%20stroke%3D%22%23279587%22%20stroke-width%3D%222%22%20stroke-dasharray%3D%223%202%22%2F%3E%3C%2Fsvg%3E)Match the final predictions.**Feature-based KD**

![Image](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(237%2C%20237%2C%20237)%22%20viewBox%3D%220%200%20320%2088%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Ctext%20x%3D%225%22%20y%3D%2222%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3ETeacher%3C%2Ftext%3E%3Crect%20x%3D%2270%22%20y%3D%225%22%20width%3D%2243%22%20height%3D%2228%22%20rx%3D%224%22%20fill%3D%22%238496ae%22%20fill-opacity%3D%220.18%22%20stroke%3D%22%238496ae%22%2F%3E%3Cpath%20d%3D%22M113%2019%20h19%22%20stroke%3D%22%238496ae%22%20stroke-width%3D%221.4%22%2F%3E%3Crect%20x%3D%22133%22%20y%3D%225%22%20width%3D%2243%22%20height%3D%2228%22%20rx%3D%224%22%20fill%3D%22%23279587%22%20fill-opacity%3D%220.7%22%20stroke%3D%22%23279587%22%2F%3E%3Cpath%20d%3D%22M176%2019%20h19%22%20stroke%3D%22%238496ae%22%20stroke-width%3D%221.4%22%2F%3E%3Crect%20x%3D%22196%22%20y%3D%225%22%20width%3D%2243%22%20height%3D%2228%22%20rx%3D%224%22%20fill%3D%22%238496ae%22%20fill-opacity%3D%220.18%22%20stroke%3D%22%238496ae%22%2F%3E%3Cpath%20d%3D%22M239%2019%20h19%22%20stroke%3D%22%238496ae%22%20stroke-width%3D%221.4%22%2F%3E%3Crect%20x%3D%22259%22%20y%3D%225%22%20width%3D%2243%22%20height%3D%2228%22%20rx%3D%224%22%20fill%3D%22%238496ae%22%20fill-opacity%3D%220.18%22%20stroke%3D%22%238496ae%22%2F%3E%3Ctext%20x%3D%225%22%20y%3D%2271%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3EStudent%3C%2Ftext%3E%3Crect%20x%3D%2270%22%20y%3D%2254%22%20width%3D%2243%22%20height%3D%2228%22%20rx%3D%224%22%20fill%3D%22%238496ae%22%20fill-opacity%3D%220.18%22%20stroke%3D%22%238496ae%22%2F%3E%3Cpath%20d%3D%22M113%2068%20h19%22%20stroke%3D%22%238496ae%22%20stroke-width%3D%221.4%22%2F%3E%3Crect%20x%3D%22133%22%20y%3D%2254%22%20width%3D%2243%22%20height%3D%2228%22%20rx%3D%224%22%20fill%3D%22%23279587%22%20fill-opacity%3D%220.7%22%20stroke%3D%22%23279587%22%2F%3E%3Cpath%20d%3D%22M176%2068%20h19%22%20stroke%3D%22%238496ae%22%20stroke-width%3D%221.4%22%2F%3E%3Crect%20x%3D%22196%22%20y%3D%2254%22%20width%3D%2243%22%20height%3D%2228%22%20rx%3D%224%22%20fill%3D%22%238496ae%22%20fill-opacity%3D%220.18%22%20stroke%3D%22%238496ae%22%2F%3E%3Cpath%20d%3D%22M239%2068%20h19%22%20stroke%3D%22%238496ae%22%20stroke-width%3D%221.4%22%2F%3E%3Crect%20x%3D%22259%22%20y%3D%2254%22%20width%3D%2243%22%20height%3D%2228%22%20rx%3D%224%22%20fill%3D%22%238496ae%22%20fill-opacity%3D%220.18%22%20stroke%3D%22%238496ae%22%2F%3E%3Cpath%20d%3D%22M154%2033%20V54%22%20stroke%3D%22%23279587%22%20stroke-width%3D%222%22%20stroke-dasharray%3D%223%202%22%2F%3E%3C%2Fsvg%3E)Match intermediate representations.**Relation-based KD**

![Image](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(237%2C%20237%2C%20237)%22%20viewBox%3D%220%200%20320%2088%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Ctext%20x%3D%225%22%20y%3D%2222%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3ETeacher%3C%2Ftext%3E%3Crect%20x%3D%2270%22%20y%3D%225%22%20width%3D%2243%22%20height%3D%2228%22%20rx%3D%224%22%20fill%3D%22%238496ae%22%20fill-opacity%3D%220.18%22%20stroke%3D%22%238496ae%22%2F%3E%3Cpath%20d%3D%22M113%2019%20h19%22%20stroke%3D%22%238496ae%22%20stroke-width%3D%221.4%22%2F%3E%3Crect%20x%3D%22133%22%20y%3D%225%22%20width%3D%2243%22%20height%3D%2228%22%20rx%3D%224%22%20fill%3D%22%238496ae%22%20fill-opacity%3D%220.18%22%20stroke%3D%22%238496ae%22%2F%3E%3Cpath%20d%3D%22M176%2019%20h19%22%20stroke%3D%22%238496ae%22%20stroke-width%3D%221.4%22%2F%3E%3Crect%20x%3D%22196%22%20y%3D%225%22%20width%3D%2243%22%20height%3D%2228%22%20rx%3D%224%22%20fill%3D%22%23279587%22%20fill-opacity%3D%220.7%22%20stroke%3D%22%23279587%22%2F%3E%3Cpath%20d%3D%22M239%2019%20h19%22%20stroke%3D%22%238496ae%22%20stroke-width%3D%221.4%22%2F%3E%3Crect%20x%3D%22259%22%20y%3D%225%22%20width%3D%2243%22%20height%3D%2228%22%20rx%3D%224%22%20fill%3D%22%238496ae%22%20fill-opacity%3D%220.18%22%20stroke%3D%22%238496ae%22%2F%3E%3Ctext%20x%3D%225%22%20y%3D%2271%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3EStudent%3C%2Ftext%3E%3Crect%20x%3D%2270%22%20y%3D%2254%22%20width%3D%2243%22%20height%3D%2228%22%20rx%3D%224%22%20fill%3D%22%238496ae%22%20fill-opacity%3D%220.18%22%20stroke%3D%22%238496ae%22%2F%3E%3Cpath%20d%3D%22M113%2068%20h19%22%20stroke%3D%22%238496ae%22%20stroke-width%3D%221.4%22%2F%3E%3Crect%20x%3D%22133%22%20y%3D%2254%22%20width%3D%2243%22%20height%3D%2228%22%20rx%3D%224%22%20fill%3D%22%238496ae%22%20fill-opacity%3D%220.18%22%20stroke%3D%22%238496ae%22%2F%3E%3Cpath%20d%3D%22M176%2068%20h19%22%20stroke%3D%22%238496ae%22%20stroke-width%3D%221.4%22%2F%3E%3Crect%20x%3D%22196%22%20y%3D%2254%22%20width%3D%2243%22%20height%3D%2228%22%20rx%3D%224%22%20fill%3D%22%23279587%22%20fill-opacity%3D%220.7%22%20stroke%3D%22%23279587%22%2F%3E%3Cpath%20d%3D%22M239%2068%20h19%22%20stroke%3D%22%238496ae%22%20stroke-width%3D%221.4%22%2F%3E%3Crect%20x%3D%22259%22%20y%3D%2254%22%20width%3D%2243%22%20height%3D%2228%22%20rx%3D%224%22%20fill%3D%22%238496ae%22%20fill-opacity%3D%220.18%22%20stroke%3D%22%238496ae%22%2F%3E%3Cpath%20d%3D%22M91%2033%20Q153%2048%20217%2033%20M91%2054%20Q153%2040%20217%2054%22%20fill%3D%22none%22%20stroke%3D%22%23279587%22%20stroke-width%3D%221.5%22%20stroke-dasharray%3D%223%202%22%2F%3E%3Cline%20x1%3D%22217%22%20y1%3D%2233%22%20x2%3D%22217%22%20y2%3D%2254%22%20stroke%3D%22%23279587%22%20stroke-width%3D%222%22%2F%3E%3C%2Fsvg%3E)Match relationships between representations or samples.
### **Response-based distillation**

The classical approach we have discussed so far.

LKD=DKL(pt∥ps)\mathcal L_{\text{KD}}=
D_{\text{KL}}(p_t\parallel p_s)
### **Feature-based distillation**

Instead of only comparing final predictions, we compare intermediate feature representations.

Lfeature=∥ht−g(hs)∥22\mathcal L_{\text{feature}}=
\|h_t-g(h_s)\|_2^2Here, hth_t and hsh_s are intermediate teacher and student features, and gg is an optional projection used to align their dimensions.

### **Relation-based distillation**

Rather than reproducing individual features, the student learns relationships between samples, such as pairwise distances or similarities in embedding space.

There is also a separate classification based on **when and how the teacher is trained**.

| Training scheme | Description |
| --- | --- |
| Offline KD | Pretrained, frozen teacher |
| Online KD | Models learn jointly during training |
| Self-distillation | Knowledge transfer within a model or between successive generations |
| Multi-teacher KD | Student learns from multiple teachers |

These categories are covered extensively in the 2021 survey by Gou et al. ![Image](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv+1

## **8. Real-world applications and research results**

### **DistilBERT — NLP**

A smaller language model distilled from BERT.

Model size
# **−40%**

Reported speed
# **+60%**

Reported capability retained
# **97%**

Results reported by the DistilBERT authors in 2019, under their evaluation conditions.DistilBERT combines language modeling, distillation and cosine-distance losses. It is an excellent example of KD extending beyond simple image classification. ![Image](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv+1

### **DeiT — Computer Vision**

The 2021 DeiT paper introduces a special distillation token in a Vision Transformer, allowing it to learn from a teacher, typically a convolutional network.

This example demonstrates knowledge transfer between fundamentally different architectures: CNN to Transformer. ![Image](https://www.google.com/s2/favicons?domain=https://proceedings.mlr.press&sz=32)Proceedings of Machine Learning Research

### **Edge AI and embedded systems**

A practical application would be training a large object-recognition network on a GPU server and distilling it into a lightweight network intended for deployment on a mobile device, autonomous robot or embedded processor.

The objective is to obtain the best possible accuracy under constraints such as inference latency, memory and power consumption.

# **Part III — Practical demonstration**

## **9. An experiment to present in class**

I propose conducting a controlled experiment using MNIST or CIFAR-10.

Train three models:

| Model | Architecture | Training method |
| --- | --- | --- |
| A — Teacher | Large network | Cross-Entropy |
| B — Baseline | Small network | Cross-Entropy |
| C — KD Student | Same architecture as B | Cross-Entropy + KD |

Models B and C must have the same architecture. Otherwise, it becomes difficult to isolate the effect of distillation.

### **Published experimental example**

Hinton's original MNIST experiment reported the following:

### **MNIST — number of test classification errors**

Lower is betterLarge teacher

**67**

Small baseline

**146**

Small distilled student

**74**

Hinton et al., 2015, Section 3. The large teacher also used additional regularization and data augmentation. ![Image](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv
### **Training logs and evaluation**

For our own experiment, we should collect:

| Metric | Purpose |
| --- | --- |
| Training loss | Monitor optimization |
| Hard loss | Measure agreement with labels |
| Soft loss | Measure agreement with teacher |
| Validation accuracy | Monitor generalization |
| Test accuracy | Final performance comparison |
| Parameter count | Measure model size |
| Inference latency | Measure deployment performance |
| Model size in MB | Measure storage requirements |

We should also perform a temperature and alpha ablation study, controlling the other training conditions.

Suggested experimental values:

T∈{1,2,4,8}T\in\{1,2,4,8\}α∈{0,0.25,0.5,0.75,1}\alpha\in\{0,0.25,0.5,0.75,1\}These are proposed experiment settings, not universally optimal hyperparameters.

Presenting actual training curves, measurements and an ablation study would substantially strengthen the lecture at MSc level.

## **10. Limitations and critical discussion**

KD is not a guaranteed improvement. Your lecture should address its disadvantages as well.

| Limitation | Explanation |
| --- | --- |
| Teacher quality | The student can inherit incorrect predictions and biases. |
| Capacity gap | The student may be incapable of reproducing the teacher's behavior. |
| Hyperparameter sensitivity | Temperature and loss weighting require tuning. |
| Training overhead | Teacher inference introduces additional computational costs. |
| Data dependence | Transfer data must adequately represent the behaviors to be learned. |
| No guaranteed accuracy gain | A distilled student can perform worse than an independently trained student. |

It is also worth comparing KD against other compression techniques.

| Technique | Core mechanism |
| --- | --- |
| Pruning | Remove parameters or network structures |
| Quantization | Reduce numerical precision |
| Knowledge Distillation | Transfer learned behavior |
| Low-rank factorization | Approximate weight matrices with lower-rank representations |

These techniques can also be combined.

# **Part IV — Building the actual presentation**

## **11. Proposed slide structure**

| Slides | Subject |
| --- | --- |
| 1–2 | Introduction and learning objectives |
| 3–5 | Motivation and model compression |
| 6–9 | Teacher–student architecture and dark knowledge |
| 10–13 | Logits, Softmax and temperature |
| 14–16 | Cross-Entropy and KL Divergence |
| 17–20 | Combined KD loss and gradient derivation |
|  | **10-minute break** |
| 21–23 | Training algorithm and PyTorch |
| 24–27 | Advanced KD methods |
| 28–30 | Real-world case studies |
| 31–33 | Experimental results and ablation study |
| 34–35 | Limitations, summary and discussion |

## **12. Essential academic references**

**Distilling the Knowledge in a Neural Network (2015)**

Geoffrey Hinton, Oriol Vinyals, Jeff Dean.

The foundational paper. Our primary reference for classical KD and the mathematical derivation.[Read paper](https://arxiv.org/abs/1503.02531?utm_source=chatgpt.com)

Essential**Knowledge Distillation: A Survey (2021)**

Gou et al.

Comprehensive overview of architectures, knowledge types, training schemes and limitations.[Read paper](https://arxiv.org/abs/2006.05525?utm_source=chatgpt.com)

**DistilBERT (2019)**

Sanh et al.

Practical application of KD in Transformer-based language models.[Read paper](https://arxiv.org/abs/1910.01108?utm_source=chatgpt.com)

**Training Data-Efficient Image Transformers & Distillation Through Attention (2021)**

Touvron et al.

Architecture-specific distillation in Vision Transformers.Read paper

**PyTorch Knowledge Distillation Tutorial**

Reference implementation and practical experiments.Read tutorial

## **13. How I suggest we proceed together**

Since you are also learning this material, I would not start by producing the finished PowerPoint. Otherwise, you might end up memorizing slides instead of understanding the method.

**Our project roadmap**

0 / 10 completedReview the lecturer's existing presentations and requirementsLearn the prerequisites: logits, Softmax, entropy, CE and KLUnderstand classical KD from first principlesDerive the full loss function and its gradientsStudy the original Hinton paper togetherLearn advanced KD architectures and methodologiesImplement a complete practical experimentAnalyze training logs, metrics and resultsBuild the 90-minute academic presentationPrepare speaker notes and anticipated lecturer questions**What I need from you first:** upload two or three of your lecturer's existing presentations. Ideally, ones where she teaches a specific deep learning architecture or methodology.

I want to examine her mathematical depth, notation, presentation structure, teaching progression and experimental examples before we finalize ours.

Also, the Hebrew requirements mention "לוג". It is unclear whether she means logits, logarithms or training logs, so I have provisionally included all three rather than assuming.

Our goal should be that by the time you give this lecture, you can explain KD at the whiteboard, derive its loss function, implement it in PyTorch, and defend the methodology without relying on the presentation.