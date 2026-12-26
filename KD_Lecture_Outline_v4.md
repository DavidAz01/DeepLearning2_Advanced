# זיקוק ידע | מצע ההרצאה

הצעה לדיון בקבוצה · גרסה 4 · 76 שקפים · 75 דקות הוראה ועוד 5 דקות לשאלות

השאלה המובילה היא מה תלמיד יכול ללמוד מעבר לתשובה הנכונה. הכותרות באנגלית, והטקסט בעברית מסביר מה נציג ומה נאמר בכיתה. בכל שקף מתמטי יוצגו משוואה אחת ומקרא. בשקפי ההמחשה והניסוי המקורות מספקים רקע מדעי, והדוגמאות והתכנון הם של הקבוצה. טרם בוצעו אימוני המחקר.

[אוסף המאמרים של דוד](https://github.com/DavidAz01/DeepLearning2_Advanced)

| זמן | שקפים | פרק |
|---|---|---|

| 00:00–07:00 | 1–7 | פתיחה, מוטיבציה וכדאיות |
| 07:00–14:00 | 8–15 | מטרות הזיקוק ותהליך הלמידה |
| 14:00–20:00 | 16–20 | ציוני הרשת, טמפרטורה ואנטרופיה |
| 20:00–30:00 | 21–29 | פונקציית ההפסד והאינטואיציה המתמטית |
| 30:00–34:00 | 30–33 | מימוש צעד אימון |
| 34:00–40:00 | 34–41 | סוגי ידע ושיטות אימון |
| 40:00–48:00 | 42–49 | יישומים בשפה, בראייה וברובוטיקה |
| 48:00–52:00 | 50–53 | ביקורת ניסויית |
| 52:00–59:00 | 54–56 | פעילות קבוצתית ללא Kahoot |
| 59:00–73:00 | 57–75 | הצעת המחקר ומאגר האימון |
| 73:00–75:00 | 76 | סיכום וחזרה לשאלה המקורית |

## פתיחה, מוטיבציה וכדאיות · 7 דקות

### 1. שקף 1:

**א. נושא:** Knowledge Distillation — Beyond the Label  
**ב. תוכן:** פותחים בתמונת כלב ושואלים מה מודל יכול ללמד מודל אחר מעבר לתשובה ״כלב״. בסוף השיעור נחזור לאותה תמונה.  
**ג. קישור למקור:** [Hinton et al. · §2](https://arxiv.org/pdf/1503.02531)

### 2. שקף 2:

**א. נושא:** Same Answer, Different Alternatives  
**ב. תוכן:** מצביעים בין שני תלמידים. שניהם נותנים לכלב 84.38%. הראשון נותן לזאב 11.42% ולמכונית 4.20%, והשני מחליף ביניהם. זו דוגמה להמחשה, נפרדת ממאגר המחקר.  
**ג. קישור למקור:** [Hinton et al. · §2](https://arxiv.org/pdf/1503.02531)

### 3. שקף 3:

**א. נושא:** What Does the Teacher See?  
**ב. תוכן:** חושפים את תחזית המורה בדוגמה. כלב 70.54%, זאב 25.95%, מכונית 3.51%. תלמיד א׳ קרוב יותר להעדפת המורה בין החלופות. האם זה מספיק כדי לבחור בו?  
**ג. קישור למקור:** [Hinton et al. · §2](https://arxiv.org/pdf/1503.02531)

### 4. שקף 4:

**א. נושא:** A Training Method, Many Architectures  
**ב. תוכן:** מגדירים זיקוק ידע כשיטת אימון שבה מודל מקבל פיקוח ממודל אחר. אפשר לשלב ארכיטקטורות שונות ואפילו לאמן תלמיד בגודל המורה.  
**ג. קישור למקור:** [Gou et al. · KD Survey](https://arxiv.org/abs/2006.05525) · [Born-Again Networks · Table 2](https://proceedings.mlr.press/v80/furlanello18a/furlanello18a.pdf#page=7)

### 5. שקף 5:

**א. נושא:** Can the Model Run on the Boat?  
**ב. תוכן:** מציגים סירה אוטונומית עם Jetson. רשת שמזהה עצמים בשרת צריכה לעמוד גם בזמן תגובה, בזיכרון ובהספק הזמינים בסירה. זו דוגמה הנדסית מוצעת.  
**ג. קישור למקור:** [IBM · Knowledge distillation](https://www.ibm.com/think/topics/knowledge-distillation) · [Gou et al. · KD Survey](https://arxiv.org/abs/2006.05525)

### 6. שקף 6:

**א. נושא:** Four Ways to Reduce Deployment Cost  
**ב. תוכן:** משווים באיור בין הסרת רכיבים, הקטנת הדיוק המספרי, פירוק מטריצות וזיקוק לתלמיד יעיל יותר. אפשר לשלב בין השיטות. מהירות בפועל נמדדת על חומרת היעד.  
**ג. קישור למקור:** [Gou et al. · KD Survey](https://arxiv.org/abs/2006.05525)

### 7. שקף 7:

**א. נושא:** When Does Distillation Pay Off?  
**ב. תוכן:** תרגיל המחשה. האימון הנוסף עולה 1,000 דולר וכל בקשה חוסכת 0.008 דולר. לאחר 125,000 בקשות מכסים את ההשקעה, בהנחת ביצועים מספקים ועלויות קבועות. שואלים מה משתנה בשימוש נדיר.  

N = A / (cₜ − cₛ)

**מקרא:** N · requests to break even · A · extra training cost · cₜ, cₛ · measured teacher and student cost per request. Savings must be positive.

**ג. קישור למקור:** [Scaling Out AI · §22.4](https://scalablebook.icsgen-ai.org/part-5-distributed-inference/module-22-per-node-inference-efficiency/section-22.4.html)

## מטרות הזיקוק ותהליך הלמידה · 7 דקות

### 8. שקף 8:

**א. נושא:** Four Questions That Organize KD  
**ב. תוכן:** מציגים מפה שתלווה את השיעור. למה מזקקים? איזה מידע עובר? מי מלמד את מי? איך מתבצע האימון? זו חלוקה לימודית שלנו על בסיס שתי הסקירות.  
**ג. קישור למקור:** [Hu et al. · §2, Fig. 2](https://arxiv.org/pdf/2308.04268v1#page=3) · [Gou et al. · KD Survey](https://arxiv.org/abs/2006.05525)

### 9. שקף 9:

**א. נושא:** Compression and Expansion  
**ב. תוכן:** מציגים שני איורים. דחיסה מתמקדת בתלמיד חסכוני. בהרחבה מנסים לשפר הכללה ואף לעבור את ביצועי המורה באמצעות תנאי אימון עשירים יותר. אין הבטחה לשיפור.  
**ג. קישור למקור:** [Hu et al. · §2, Fig. 2](https://arxiv.org/pdf/2308.04268v1#page=3)

### 10. שקף 10:

**א. נושא:** Adaptation and Enhancement  
**ב. תוכן:** התאמה מעבירה ידע לסביבה חדשה, למשל שינוי בתנאי צילום. העשרה משלבת ידע ממורים מומחים בתלמיד שלומד כמה משימות. אלו מטרות שעשויות לחפוף.  
**ג. קישור למקור:** [Hu et al. · §2, Fig. 2](https://arxiv.org/pdf/2308.04268v1#page=3)

### 11. שקף 11:

**א. נושא:** Who Learns in Offline KD?  
**ב. תוכן:** משווים בין מורה שכבר אומן ומשקליו קפואים ובין תלמיד שמתעדכן. בזיקוק ישיר של פלטים סדר המחלקות חייב להתאים בין הרשתות.  
**ג. קישור למקור:** [Hinton et al. · §2](https://arxiv.org/pdf/1503.02531)

### 12. שקף 12:

**א. נושא:** One Input, Two Training Signals  
**ב. תוכן:** אותו קלט מעובד נכנס לשתי הרשתות. התלמיד לומד מהתווית ומהמורה. חץ הגרדיאנט חוזר לתלמיד בלבד. בסיום מסירים את המורה.  
**ג. קישור למקור:** [Hinton et al. · §2](https://arxiv.org/pdf/1503.02531) · [PyTorch · KD tutorial](https://pytorch.org/tutorials/beginner/knowledge_distillation_tutorial.html)

### 13. שקף 13:

**א. נושא:** Hard Labels and Soft Targets  
**ב. תוכן:** מציגים את התווית החד־משמעית של הכלב מול ההסתברויות של המורה. התווית מגיעה מהמאגר והחלופות מהמודל. השיוך לזאב עשוי לשקף דמיון חזותי או הטיה.  
**ג. קישור למקור:** [Hinton et al. · §2](https://arxiv.org/pdf/1503.02531)

### 14. שקף 14:

**א. נושא:** What Would Be a Fair Comparison?  
**ב. תוכן:** מציבים לצד המורה שני תלמידים זהים בארכיטקטורה ובתנאי האימון. האחד לומד מתוויות בלבד והשני גם מהמורה. מבקשים לזהות איזה פער מבודד את תרומת הזיקוק.  
**ג. קישור למקור:** [Cho & Hariharan · Table 1](https://arxiv.org/pdf/1910.01348) · [PyTorch · KD tutorial](https://pytorch.org/tutorials/beginner/knowledge_distillation_tutorial.html)

### 15. שקף 15:

**א. נושא:** MNIST — Can the Student Close the Gap?  
**ב. תוכן:** בניסוי המקורי על ספרות בכתב יד המורה טעה 67 פעמים, התלמיד הרגיל 146 והתלמיד המזוקק 74 מתוך 10,000. חושפים את המספר האחרון אחרי ניחוש. זו ירידה יחסית של 49.3% בשגיאות התלמיד.  
**ג. קישור למקור:** [Hinton et al. · §3](https://arxiv.org/pdf/1503.02531#page=4)

## ציוני הרשת, טמפרטורה ואנטרופיה · 6 דקות

### 16. שקף 16:

**א. נושא:** From Pixels to Logits  
**ב. תוכן:** עוקבים מהתמונה לשכבה האחרונה. הציונים הגולמיים בדוגמה הם 3, 2 ו־0 לכלב, זאב ומכונית. ציון אפס עדיין מאפשר הסתברות חיובית.  
**ג. קישור למקור:** [Hinton et al. · §2](https://arxiv.org/pdf/1503.02531)

### 17. שקף 17:

**א. נושא:** Softmax Turns Scores into Probabilities  
**ב. תוכן:** מחשבים את הסתברות הכלב. בטמפרטורה 1 מחלקים את האקספוננט של 3 בסכום האקספוננטים של כל הציונים ומקבלים כ־70.54%.  

pᵢ(T) = exp(uᵢ/T) / Σⱼ exp(uⱼ/T)

**מקרא:** uᵢ · teacher score for class i · T · positive temperature chosen by the trainer · exp · exponential · Σⱼ · sum over all classes j · pᵢ · normalized probability.

**ג. קישור למקור:** [Hinton et al. · §2](https://arxiv.org/pdf/1503.02531)

### 18. שקף 18:

**א. נושא:** Turn Up the Temperature  
**ב. תוכן:** בהדגמה מזיזים את הטמפרטורה מ־1 ל־2 ול־4. הסתברות הכלב יורדת מ־70.54% ל־54.65% ול־44.42%. סדר המחלקות נשמר. שואלים מה קורה בטמפרטורה גבוהה מאוד.  
**ג. קישור למקור:** [Hinton et al. · §2](https://arxiv.org/pdf/1503.02531)

### 19. שקף 19:

**א. נושא:** How Spread Out Is the Prediction?  
**ב. תוכן:** מגדירים אנטרופיה כמדד לפיזור ההסתברויות. משווים בין התפלגות מרוכזת לאחידה ומראים את ערך האנטרופיה המשתנה בהדגמה. אנטרופיה גבוהה כשלעצמה אינה מעידה שהמודל טעה.  

H(p) = −Σᵢ pᵢ ln pᵢ

**מקרא:** pᵢ · probability from softmax · Σᵢ · sum over classes · ln · natural logarithm · minus sign · makes the result nonnegative · H · entropy in nats.

**ג. קישור למקור:** [Dive into Deep Learning · Information Theory](https://classic.d2l.ai/d2l-en.pdf#page=952)

### 20. שקף 20:

**א. נושא:** Focus on the Alternatives  
**ב. תוכן:** מסירים את מחלקת האמת ומנרמלים מחדש את ההסתברויות של זאב ומכונית. מחשבים עליהן את אותה אנטרופיה. זו הפעולה שתשמש אותנו בהמשך לבחירת מספר החלופות בניסוי.  

rᵢ = pᵢ / (1 − pᵧ), i ≠ y

**מקרא:** y · dataset label · i · alternative class · pᵢ, pᵧ · teacher probabilities · 1 − pᵧ · total alternative mass · rᵢ · conditional share.

**ג. קישור למקור:** [Zhao et al. · DKD, §3](https://arxiv.org/pdf/2203.08679) · [Dive into Deep Learning · Information Theory](https://classic.d2l.ai/d2l-en.pdf#page=952)

## פונקציית ההפסד והאינטואיציה המתמטית · 10 דקות

### 21. שקף 21:

**א. נושא:** Learning from the Label  
**ב. תוכן:** מחשבים הפסד סיווג כשיש תווית נכונה אחת. ככל שהתלמיד נותן לתשובה הנכונה הסתברות גבוהה יותר, ההפסד קטן.  

L_CE = −ln qᵧ(1)

**מקרא:** y · dataset label · qᵧ(1) · student probability of that label at temperature 1 · −ln · negative natural log · L_CE · label loss.

**ג. קישור למקור:** [Hinton et al. · §2](https://arxiv.org/pdf/1503.02531) · [PyTorch · KD tutorial](https://pytorch.org/tutorials/beginner/knowledge_distillation_tutorial.html)

### 22. שקף 22:

**א. נושא:** A Tie on Label Loss  
**ב. תוכן:** בשני התלמידים הסתברות הכלב זהה ולכן גם ערך ההפסד זהה, כ־0.16985 לפי הערכים לפני עיגול. אף על פי כן הגרדיאנטים ביחס לציונים עשויים להיות שונים.  
**ג. קישור למקור:** [Hinton et al. · §2](https://arxiv.org/pdf/1503.02531)

### 23. שקף 23:

**א. נושא:** A Shared Temperature  
**ב. תוכן:** מעבירים גם את ציוני התלמיד דרך Softmax באותה טמפרטורה שנבחרה למורה. רכיב התווית האמיתית ממשיך להשתמש בטמפרטורה 1.  

qᵢ(T) = softmax(v/T)ᵢ

**מקרא:** v · student logits · T · temperature shared with the teacher · softmax · probability normalization · qᵢ · student probability for class i.

**ג. קישור למקור:** [Hinton et al. · §2](https://arxiv.org/pdf/1503.02531)

### 24. שקף 24:

**א. נושא:** Compare the Full Distributions  
**ב. תוכן:** מסבירים כיצד KL מודד את הפער בין שתי ההתפלגויות. מדגישים שהמורה קובע את משקל כל איבר וששינוי הכיוון עשוי לשנות את התוצאה.  

D_KL(p ‖ q) = Σᵢ pᵢ ln(pᵢ / qᵢ)

**מקרא:** pᵢ, qᵢ · teacher and student probabilities at the same temperature · i · class · Σ · sum · ln · natural log · D_KL · directed divergence.

**ג. קישור למקור:** [Hinton et al. · §2](https://arxiv.org/pdf/1503.02531) · [Dive into Deep Learning · Information Theory](https://classic.d2l.ai/d2l-en.pdf#page=952)

### 25. שקף 25:

**א. נושא:** Why Soft Cross-Entropy Also Works  
**ב. תוכן:** מפרקים את האנטרופיה הצולבת לרכיב התלוי במורה בלבד ולפער בין הרשתות. כשהמורה קפוא שני ההפסדים נותנים אותו גרדיאנט לתלמיד.  

CE(p,q) = H(p) + D_KL(p ‖ q)

**מקרא:** p, q · teacher and student outputs · CE · soft cross-entropy · H · teacher entropy · D_KL · forward divergence.

**ג. קישור למקור:** [Dive into Deep Learning · Information Theory](https://classic.d2l.ai/d2l-en.pdf#page=952) · [Hinton et al. · §2](https://arxiv.org/pdf/1503.02531)

### 26. שקף 26:

**א. נושא:** KL Breaks the Tie  
**ב. תוכן:** בוחרים טמפרטורה 2 ועוברים בין התלמידים. ערך KL של א׳ הוא 0.02599 ושל ב׳ 0.13076. ההפסד מהתווית עדיין זהה. מבקשים מהכיתה להסביר את ההבדל.  
**ג. קישור למקור:** [Hinton et al. · §2](https://arxiv.org/pdf/1503.02531)

### 27. שקף 27:

**א. נושא:** What Reaches the Student?  
**ב. תוכן:** מסבירים את כיוון העדכון עבור הזאב. אם התלמיד מקצה לו פחות הסתברות מהמורה, הנגזרת לפי הציון שלילית. גזירה מלאה נשמרת לגיבוי.  

∂L_soft / ∂vᵢ = (qᵢ(T) − pᵢ(T)) / T

**מקרא:** L_soft · forward KL · ∂/∂vᵢ · derivative with respect to student logit i · qᵢ, pᵢ · student and teacher probabilities · T · chosen temperature.

**ג. קישור למקור:** [Hinton et al. · §2](https://arxiv.org/pdf/1503.02531)

### 28. שקף 28:

**א. נושא:** Why Scale the Soft Loss?  
**ב. תוכן:** בטמפרטורות גבוהות הפער בין ההסתברויות קטן בקירוב ביחס הפוך לטמפרטורה, והנגזרת מוסיפה גורם הפוך נוסף. לכן מכפילים את רכיב הזיקוק בריבוע הטמפרטורה.  
**ג. קישור למקור:** [Hinton et al. · §2](https://arxiv.org/pdf/1503.02531)

### 29. שקף 29:

**א. נושא:** Balance the Two Signals  
**ב. תוכן:** בהדגמה משנים את משקל המורה בין 0, חצי ו־1. רואים כיצד משתנה ההפסד המשולב כאשר התחזיות עצמן נשארות קבועות. משקלים שווים אינם מבטיחים גרדיאנטים שווים.  

L = (1 − α)L_CE + αT²L_soft

**מקרא:** L · student objective · L_CE · label loss · L_soft · teacher-to-student KL · α · chosen teacher weight · 1 − α · label weight · T² · gradient compensation.

**ג. קישור למקור:** [Hinton et al. · §2](https://arxiv.org/pdf/1503.02531) · [PyTorch · KD tutorial](https://pytorch.org/tutorials/beginner/knowledge_distillation_tutorial.html)

## מימוש צעד אימון · 4 דקות

### 30. שקף 30:

**א. נושא:** Freeze the Teacher  
**ב. תוכן:** מראים בקוד כיצד טוענים מורה, מקפיאים את הפרמטרים ומגדירים מצב הערכה. מזהים את ההבדל בין eval לבין no_grad. האופטימייזר מקבל רק את פרמטרי התלמיד.  
**ג. קישור למקור:** [PyTorch · KD tutorial](https://pytorch.org/tutorials/beginner/knowledge_distillation_tutorial.html)

### 31. שקף 31:

**א. נושא:** Forward Both Networks  
**ב. תוכן:** מעבירים את אותה אצווה למורה ולתלמיד. מצביעים על השורות שמחזירות את הציונים ועל המידות שצריכות להתאים לפני ההשוואה.  
**ג. קישור למקור:** [PyTorch · KD tutorial](https://pytorch.org/tutorials/beginner/knowledge_distillation_tutorial.html)

### 32. שקף 32:

**א. נושא:** Calculate the Two Losses  
**ב. תוכן:** מראים את ההתאמה בין המשוואה לקוד. תוויות האמת משמשות לחישוב Cross-Entropy. בחישוב KL מעבירים תחילה את לוג הסתברויות התלמיד ואחר כך את הסתברויות המורה.  
**ג. קישור למקור:** [PyTorch · KD tutorial](https://pytorch.org/tutorials/beginner/knowledge_distillation_tutorial.html)

### 33. שקף 33:

**א. נושא:** Update and Deploy  
**ב. תוכן:** מבצעים איפוס גרדיאנטים לפני הצעד, גזירה לאחור ועדכון משקלים. חוזרים על התהליך באצוות ובאפוקים. בסיום מדגימים חיזוי מתמונה חדשה באמצעות התלמיד בלבד.  
**ג. קישור למקור:** [PyTorch · KD tutorial](https://pytorch.org/tutorials/beginner/knowledge_distillation_tutorial.html)

## סוגי ידע ושיטות אימון · 6 דקות

### 34. שקף 34:

**א. נושא:** What Can a Teacher Transfer?  
**ב. תוכן:** ממפים שלושה סוגי מידע. התפלגות הפלט, ייצוג פנימי או קשרים בין דוגמאות. מראים באיזו נקודה ברשת נאסף כל סוג.  
**ג. קישור למקור:** [Gou et al. · KD Survey](https://arxiv.org/abs/2006.05525) · [Hu et al. · §2, Fig. 2](https://arxiv.org/pdf/2308.04268v1#page=3)

### 35. שקף 35:

**א. נושא:** FitNets — Learn from a Hidden Layer  
**ב. תוכן:** שכבת ביניים במורה מספקת יעד לשכבה בתלמיד. כאשר הממדים שונים לומדים היטל מתאים. לאחר שלב ההכוונה עוברים לאימון התלמיד השלם.  
**ג. קישור למקור:** [FitNets · Eq. 3](https://arxiv.org/pdf/1412.6550)

### 36. שקף 36:

**א. נושא:** Relational KD — Preserve Geometry  
**ב. תוכן:** מציגים שלוש תמונות כנקודות במרחב ייצוג. התלמיד מנסה לשמר מרחקים מנורמלים וזוויות בין דוגמאות גם כאשר ממד הייצוג שונה.  
**ג. קישור למקור:** [Relational KD · §3.2](https://openaccess.thecvf.com/content_CVPR_2019/papers/Park_Relational_Knowledge_Distillation_CVPR_2019_paper.pdf)

### 37. שקף 37:

**א. נושא:** One Student, Several Teachers  
**ב. תוכן:** משווים שלושה מורים עם תחזיות שונות. ממוצע משוקלל הוא אפשרות אחת כאשר המחלקות תואמות. שואלים מה קורה כאשר מורה אחד טועה בביטחון גבוה.  
**ג. קישור למקור:** [Hu et al. · §2, Fig. 2](https://arxiv.org/pdf/2308.04268v1#page=3) · [Gou et al. · KD Survey](https://arxiv.org/abs/2006.05525)

### 38. שקף 38:

**א. נושא:** Peers and Successive Generations  
**ב. תוכן:** מציגים באיור שתי רשתות שמתאמנות במקביל ולצדן מצב שבו מודל מאומן מלמד דור חדש באותה ארכיטקטורה. מחדדים מי מתעדכן ומתי.  
**ג. קישור למקור:** [Deep Mutual Learning · §3.1](https://openaccess.thecvf.com/content_cvpr_2018/papers/Zhang_Deep_Mutual_Learning_CVPR_2018_paper.pdf) · [Born-Again Networks · Table 2](https://proceedings.mlr.press/v80/furlanello18a/furlanello18a.pdf#page=7)

### 39. שקף 39:

**א. נושא:** Split the Teacher Signal  
**ב. תוכן:** מפרידים בין הסיכוי למחלקת האמת מול כל השאר לבין היחסים הפנימיים בין החלופות. ככל שהמורה בטוח יותר בתשובה הנכונה, המקדם של רכיב החלופות בזיקוק הקלאסי קטן.  

D_KL(p ‖ q) = L_target + (1 − pᵧ)L_other

**מקרא:** p, q · teacher and student probabilities · y · true class · pᵧ · teacher probability for y · L_target · binary KL · L_other · conditional KL · D_KL · full divergence.

**ג. קישור למקור:** [Zhao et al. · DKD, §3](https://arxiv.org/pdf/2203.08679)

### 40. שקף 40:

**א. נושא:** Decoupled Knowledge Distillation  
**ב. תוכן:** ב־DKD בוחרים שני משקלים נפרדים לרכיבי הזיקוק. במחקר שלנו נשנה רק את צורת ההשוואה בין החלופות. רכיב התוויות וההשוואה הבינארית נשארים זהים.  

L_DKD = a L_target + b L_other

**מקרא:** L_DKD · soft objective before temperature scaling · a, b · experiment settings · L_target · target versus rest · L_other · conditional alternative mismatch.

**ג. קישור למקור:** [Zhao et al. · DKD, §3](https://arxiv.org/pdf/2203.08679) · [MDistiller · DKD code](https://github.com/megvii-research/mdistiller/blob/master/mdistiller/distillers/DKD.py)

### 41. שקף 41:

**א. נושא:** Read a Published Benchmark  
**ב. תוכן:** בטבלה 6 במאמר DKD, על CIFAR-100, דיוק המורה 79.42%, התלמיד ללא זיקוק 72.50%, זיקוק רגיל 73.33% ו־DKD הגיע ל־76.32%. אלו ממוצעי חמש הרצות מהמאמר ולא תוצאות הקבוצה.  
**ג. קישור למקור:** [DKD · Table 6](https://arxiv.org/pdf/2203.08679#page=6)

## יישומים בשפה, בראייה וברובוטיקה · 8 דקות

### 42. שקף 42:

**א. נושא:** DistilBERT — A Smaller Language Model  
**ב. תוכן:** משווים בין 110 ל־66 מיליון פרמטרים ובין ציוני GLUE של 79.5 ו־77.0. נשמרו כ־60% מהפרמטרים וכ־97% מהציון המסוים הזה. מסבירים מדוע אי אפשר להכליל את היחס לכל משימת שפה.  
**ג. קישור למקור:** [DistilBERT · Tables 1 & 3](https://arxiv.org/pdf/1910.01108)

### 43. שקף 43:

**א. נושא:** Can We Learn from Text Alone?  
**ב. תוכן:** כשממשק המורה מחזיר רק טקסט, אפשר לאמן את התלמיד על רצפי מילים שהמורה יצר. משווים זאת להתאמת ההתפלגות המלאה בכל צעד. תשובה שנוצרה אינה חושפת בהכרח את מנגנון ההחלטה של המורה.  
**ג. קישור למקור:** [Kim & Rush · EMNLP 2016](https://aclanthology.org/D16-1139/)

### 44. שקף 44:

**א. נושא:** A Small Model for Support Tickets  
**ב. תוכן:** מציגים פנייה על חיוב כפול. מורה מייצר סיווג לפניות, בודקים ידנית מדגם ומסננים כפילויות, שגיאות וחוסר גיוון. התלמיד מתמחה במיון פניות. זו דוגמה יישומית ללא הבטחת חיסכון.  
**ג. קישור למקור:** [Distil Labs · Industry example](https://www.distillabs.ai/learn/knowledge-distillation-explained/) · [Kim & Rush · EMNLP 2016](https://aclanthology.org/D16-1139/)

### 45. שקף 45:

**א. נושא:** Policy Distillation — Learning to Act  
**ב. תוכן:** מראים כיצד ערכי פעולות של סוכן במשחק הופכים להעדפות שהתלמיד לומד. בניסוי Pong דווחו 16.2 נקודות למורה ו־16.3 לתלמיד KL. זהו ניקוד משחק ולא אחוז דיוק.  
**ג. קישור למקור:** [Policy Distillation · Table 1](https://arxiv.org/pdf/1511.06295)

### 46. שקף 46:

**א. נושא:** DeiT — Can a CNN Teach a Transformer?  
**ב. תוכן:** מציגים אסימון זיקוק נפרד. בניסוי DeiT-B ברזולוציה 224, עם אסימון סיווג יחיד, זיקוק רך הגיע ל־81.8% וזיקוק קשיח ל־83.0%. בשילוב שני ראשים התקבלו 83.4%. מפרידים בין שינוי היעד לשינוי הארכיטקטורה.  
**ג. קישור למקור:** [DeiT · §4, Table 3](https://arxiv.org/pdf/2012.12877#page=10)

### 47. שקף 47:

**א. נושא:** RadarDistill — Train with LiDAR, Deploy with Radar  
**ב. תוכן:** מציגים אותה סצנה דרך שני חיישנים. למורה יש מידע מ־LiDAR, והתלמיד מקבל נתוני רדאר. באימון מועברים ייצוגים פנימיים. בתצורת הרדאר בלבד התלמיד פועל ללא LiDAR בזמן ההסקה.  
**ג. קישור למקור:** [RadarDistill · CVPR 2024](https://openaccess.thecvf.com/content/CVPR2024/papers/Bang_RadarDistill_Boosting_Radar-based_Object_Detection_Performance_via_Knowledge_Distillation_from_CVPR_2024_paper.pdf)

### 48. שקף 48:

**א. נושא:** RadarDistill — Which Component Helped?  
**ב. תוכן:** מראים את טבלה 3 על נתוני האימות של nuScenes. מדד הזיהוי mAP עולה מ־5.4 ל־6.4 לאחר שיפור ייצוג הרדאר, ל־10.9 עם זיקוק מאפיינים ברמה נמוכה ול־11.2 עם זיקוק נוסף ברמה גבוהה. מבודדים את התרומה בכל שלב.  
**ג. קישור למקור:** [RadarDistill · Table 3](https://openaccess.thecvf.com/content/CVPR2024/papers/Bang_RadarDistill_Boosting_Radar-based_Object_Detection_Performance_via_Knowledge_Distillation_from_CVPR_2024_paper.pdf#page=7)

### 49. שקף 49:

**א. נושא:** What Changes Across Applications?  
**ב. תוכן:** משווים בשלוש שורות את האות שעובר מהמורה. בסיווג תמונה זו התפלגות, בדוגמת השפה זה רצף טקסט וברדאר אלה ייצוגים מרחביים. שואלים מה זמין רק באימון בכל אחת מהדוגמאות.  
**ג. קישור למקור:** [Zhao et al. · DKD, §3](https://arxiv.org/pdf/2203.08679) · [Kim & Rush · EMNLP 2016](https://aclanthology.org/D16-1139/) · [RadarDistill · CVPR 2024](https://openaccess.thecvf.com/content/CVPR2024/papers/Bang_RadarDistill_Boosting_Radar-based_Object_Detection_Performance_via_Knowledge_Distillation_from_CVPR_2024_paper.pdf)

## ביקורת ניסויית · 4 דקות

### 50. שקף 50:

**א. נושא:** Is a Stronger Teacher Always Better?  
**ב. תוכן:** במאמר של Cho ו־Hariharan תלמיד ResNet18 הגיע לשגיאה של 30.24% באימון רגיל ול־30.95% עם מורה ResNet50 בתנאי הניסוי. מציגים את פער הקיבולת כהסבר אפשרי ובוחנים גם את בחירת התלמיד.  
**ג. קישור למקור:** [Cho & Hariharan · Table 1](https://arxiv.org/pdf/1910.01348) · [DisWOT · CVPR 2023](https://openaccess.thecvf.com/content/CVPR2023/papers/Dong_DisWOT_Student_Architecture_Search_for_Distillation_WithOut_Training_CVPR_2023_paper.pdf)

### 51. שקף 51:

**א. נושא:** Can We Trust a One-Point Gain?  
**ב. תוכן:** מציגים מקרה מתוך מדריך לימודי. התלמיד השיג 74% בטמפרטורה 2 ו־75% בטמפרטורה 6. הכיתה מצביעה אם ההפרש מוכיח שהטמפרטורה השנייה עדיפה.  
**ג. קישור למקור:** [Analytics Vidhya · Case study](https://www.analyticsvidhya.com/blog/2022/01/knowledge-distillation-theory-and-end-to-end-case-study/)

### 52. שקף 52:

**א. נושא:** Find the Confounder  
**ב. תוכן:** חושפים שהקוד המוצג משתמש באותו אובייקט תלמיד ללא אתחול מחדש גלוי. ייתכן שהמשך האימון מסביר את השיפור. מציעים שתי ריצות מאותו אתחול, תקציב שווה ובחירת הגדרות על אימות בלבד.  
**ג. קישור למקור:** [Analytics Vidhya · Case study](https://www.analyticsvidhya.com/blog/2022/01/knowledge-distillation-theory-and-end-to-end-case-study/)

### 53. שקף 53:

**א. נושא:** Should We Distill This Model?  
**ב. תוכן:** בוחנים את הסירה ופניות השירות לפי איכות המורה, ייצוגיות הדאטה, תדירות השימוש ועלות האימון. בודקים דיוק של תלמיד ללא זיקוק לפני החלטה ומודדים השהיה על החומרה המיועדת.  
**ג. קישור למקור:** [Scaling Out AI · §22.4](https://scalablebook.icsgen-ai.org/part-5-distributed-inference/module-22-per-node-inference-efficiency/section-22.4.html) · [Cho & Hariharan · Table 1](https://arxiv.org/pdf/1910.01348)

## פעילות קבוצתית ללא Kahoot · 7 דקות

### 54. שקף 54:

**א. נושא:** What Survives a Shuffle?  
**ב. תוכן:** 90 שניות. משווים את ההתפלגויות 70%, 20%, 8%, 2% ו־70%, 2%, 20%, 8%. מבקשים לזהות מה נשמר ומה השתנה. המיקום של התשובה המובילה נשמר, אך שיוך יתר ההסתברויות השתנה.  
**ג. קישור למקור:** [Born-Again Networks · Table 2](https://proceedings.mlr.press/v80/furlanello18a/furlanello18a.pdf#page=7)

### 55. שקף 55:

**א. נושא:** Predict the Experiment  
**ב. תוכן:** שלוש דקות. כל קבוצה מדרגת מהשגיאה הנמוכה לגבוהה את המורה, התלמיד שלמד מהפלט המלא ותלמיד DKPP שלמד מפלט מעורבב. נותנים 90 שניות לדיון, דקה להשוואת נימוקים וחצי דקה להצבעה.  
**ג. קישור למקור:** [Born-Again Networks · Table 2](https://proceedings.mlr.press/v80/furlanello18a/furlanello18a.pdf#page=7)

### 56. שקף 56:

**א. נושא:** Reveal the Results  
**ב. תוכן:** שתיים וחצי דקות. בטבלה 2 בארבע תצורות DenseNet הזיקוק המלא השיג שגיאה נמוכה מ־DKPP, ו־DKPP שיפר מול המורה. בדגם 80-120 השגיאות בהתאמה 16.00%, 16.34%, 16.87%. נקודה לכל זיהוי נכון של תכונה שנשמרה, דירוג ומגבלה. לא ניתן לבודד מכאן את תרומת האנטרופיה לבדה.  
**ג. קישור למקור:** [Born-Again Networks · Table 2](https://proceedings.mlr.press/v80/furlanello18a/furlanello18a.pdf#page=7)

## הצעת המחקר ומאגר האימון · 14 דקות

### 57. שקף 57:

**א. נושא:** How Much of the Teacher Signal Is Useful?  
**ב. תוכן:** שואלים מה מהידע של המורה רלוונטי למשימה. מחקר על פירוק מידע מבחין בין התאמת ייצוגים להעברת מידע שימושי. בניסוי נשלוט במספר החלופות המפורטות. זה מדד לפירוט, ולא מדידה ישירה של כמות הידע.  
**ג. קישור למקור:** [Hu et al. · §7.2](https://arxiv.org/pdf/2308.04268v1#page=14) · [Dissanayake et al. · AISTATS 2025](https://proceedings.mlr.press/v258/dissanayake25a.html)

### 58. שקף 58:

**א. נושא:** Why Study the Non-Target Classes?  
**ב. תוכן:** מחקר בזיקוק בין סוגי חישה מצא קשר בין פערי התחזיות המשניות לבין ביצועי התלמיד. זה מניע לבדוק את החלופות. הממצאים אינם מוכיחים שהקצאה לפי אנטרופיה תשפר סיווג תמונות מאותה צורת קלט.  
**ג. קישור למקור:** [Chen et al. · Neural Networks 2026](https://doi.org/10.1016/j.neunet.2026.109050) · [Zhao et al. · DKD, §3](https://arxiv.org/pdf/2203.08679)

### 59. שקף 59:

**א. נושא:** Where Can Distillation Be Selective?  
**ב. תוכן:** מציגים שלוש אפשרויות. בחירת מיקומים מרחביים בגילוי עצמים, שינוי משקלי פיקוח לפי דוגמה בזיהוי פעילות מחיישני תנועה ושינוי מספר המחלקות לאורך האימון. בניסוי שלנו משתנה מספר החלופות בין תמונות.  
**ג. קישור למקור:** [Pivotal positions · NeurIPS 2022](https://proceedings.nips.cc/paper_files/paper/2022/hash/8625a8c2be8ba5197b7a14833dbea8ac-Abstract-Conference.html) · [Xie · IMU preprint](https://arxiv.org/abs/2608.24904) · [DeepKD · Dynamic Top-K](https://arxiv.org/pdf/2505.15133)

### 60. שקף 60:

**א. נושא:** Does entropy-based allocation of K improve accuracy over shuffling the same K values across images?  
**ב. תוכן:** נשאל באנגלית אם בחירת מספר החלופות לפי פיזור תחזית המורה על כל תמונה משפרת את דיוק התלמיד לעומת ערבוב אותם מספרים בין התמונות. K הוא מספר החלופות המפורטות. יש תקדים לרעיון בכתב יד, ולכן איננו טוענים לראשוניות.  
**ג. קישור למקור:** [Zhao et al. · DKD, §3](https://arxiv.org/pdf/2203.08679) · [Raja & Vats · §5.1.3, manuscript](https://www.researchgate.net/publication/392469859_Capacity-Aware_Knowledge_Distillation_Redefining_KL_Divergence_for_Training_Compact_Neural_Models)

### 61. שקף 61:

**א. נושא:** Meet CIFAR-100  
**ב. תוכן:** מראים גלריה מתוכננת של 20 תמונות אמיתיות מסט האימון, תחילה ללא שמות. הקהל מנסה לזהות שתיים מהן לפני חשיפת התוויות. במאגר 60,000 תמונות צבע בגודל 32 על 32 פיקסלים.  
**ג. קישור למקור:** [CIFAR-100 · University of Toronto](https://www.cs.toronto.edu/~kriz/cifar.html)

### 62. שקף 62:

**א. נושא:** One Image, Two Labels  
**ב. תוכן:** מגדילים דוגמה של דולפין. התווית המפורטת היא דולפין וקבוצת העל היא יונקים ימיים. המאגר מחולק ל־100 מחלקות מפורטות ו־20 קבוצות על. נאמן לפי התווית המפורטת בלבד.  
**ג. קישור למקור:** [CIFAR-100 · University of Toronto](https://www.cs.toronto.edu/~kriz/cifar.html)

### 63. שקף 63:

**א. נושא:** Why Is This Dataset Challenging?  
**ב. תוכן:** משווים תמונות דומות ממחלקות שונות ושתי תמונות שונות מאותה מחלקה. מפרידים בין קושי שנובע מהרזולוציה לבין שונות בתוך מחלקה. לכל תמונה 99 חלופות, ולכן אפשר לבחון בחירה של 4 או 12.  
**ג. קישור למקור:** [CIFAR-100 · University of Toronto](https://www.cs.toronto.edu/~kriz/cifar.html) · [Zhao et al. · DKD, §3](https://arxiv.org/pdf/2203.08679)

### 64. שקף 64:

**א. נושא:** Training, Validation and Test  
**ב. תוכן:** במאגר הרשמי 500 תמונות אימון ו־100 מבחן בכל מחלקה. מוצע להקצות 450 לאימון התלמיד ו־50 לאימות בכל מחלקה. בסך הכול 45,000 לאימון, 5,000 לאימות ו־10,000 למבחן סופי. אם המורה ראה את 50 אלף התמונות, ההפרדה באימות תקפה לתלמיד בלבד.  
**ג. קישור למקור:** [CIFAR-100 · University of Toronto](https://www.cs.toronto.edu/~kriz/cifar.html) · [MDistiller · CIFAR-100](https://github.com/megvii-research/mdistiller/blob/master/mdistiller/dataset/cifar100.py)

### 65. שקף 65:

**א. נושא:** One Image, Two Views of Training  
**ב. תוכן:** לחישוב האנטרופיה המקדים טוענים תמונה ללא עיבוד אקראי. באימון מוסיפים שוליים, חותכים, מאפשרים היפוך אופקי ומנרמלים ערוצי צבע. המורה והתלמיד מקבלים אותה גרסה מעובדת. באימות ובמבחן העיבוד קבוע.  
**ג. קישור למקור:** [MDistiller · CIFAR-100](https://github.com/megvii-research/mdistiller/blob/master/mdistiller/dataset/cifar100.py)

### 66. שקף 66:

**א. נושא:** Teacher — ResNet32×4  
**ב. תוכן:** עוקבים מאצווה של 64 תמונות לשכבת פתיחה בת 32 ערוצים ולשלושה שלבים עם 64, 128 ו־256 ערוצים. בכל שלב חמישה בלוקים שיוריים. לאחר מיצוע מרחבי מתקבלים 100 ציונים לתמונה. המורה קפוא.  
**ג. קישור למקור:** [MDistiller · ResNet](https://github.com/megvii-research/mdistiller/blob/master/mdistiller/models/cifar/resnet.py) · [MDistiller · Training recipe](https://github.com/megvii-research/mdistiller/blob/master/configs/cifar100/dkd/res32x4_res8x4.yaml)

### 67. שקף 67:

**א. נושא:** Student — ResNet8×4  
**ב. תוכן:** מציגים את אותו תרשים בקנה מידה זהה. לתלמיד בלוק אחד בכל שלב, והוא עדיין מפיק 100 ציונים באותו סדר מחלקות. רק המשקלים שלו מתעדכנים.  
**ג. קישור למקור:** [MDistiller · ResNet](https://github.com/megvii-research/mdistiller/blob/master/mdistiller/models/cifar/resnet.py)

### 68. שקף 68:

**א. נושא:** What Actually Gets Smaller?  
**ב. תוכן:** משווים חמישה בלוקים מול אחד בכל שלב. מציגים גם את גדלי המפות 32, 16 ו־8 פיקסלים בכל ציר. בחלק המעשי יימדדו פרמטרים, גודל קובץ, זיכרון וזמן הסקה. בחירת K במהלך האימון אינה משנה את גודל התלמיד בפריסה.  
**ג. קישור למקור:** [MDistiller · ResNet](https://github.com/megvii-research/mdistiller/blob/master/mdistiller/models/cifar/resnet.py) · [DKD · Table 6](https://arxiv.org/pdf/2203.08679#page=6)

### 69. שקף 69:

**א. נושא:** Same Confidence, Different Alternatives  
**ב. תוכן:** בשתי תמונות דמיוניות המורה נותן למחלקת האמת 80%. לאחר הוצאתה ונרמול היתר, בתמונה אחת החלופות מתפלגות 80%, 10%, 10% ובשנייה שליש לכל חלופה. האנטרופיות הן כ־0.64 ו־1.10 ביחידות טבעיות.  
**ג. קישור למקור:** [Zhao et al. · DKD, §3](https://arxiv.org/pdf/2203.08679) · [Dive into Deep Learning · Information Theory](https://classic.d2l.ai/d2l-en.pdf#page=952)

### 70. שקף 70:

**א. נושא:** Assign Four or Twelve Alternatives  
**ב. תוכן:** מחשבים אנטרופיה מותנית של המורה בטמפרטורה 4 ומדרגים את תמונות האימון. בחצי התחתון נפרט 4 חלופות ובעליון 12. אלה ערכי פיילוט מוצעים. מספר החלופות קבוע לכל מזהה, והמחלקות עצמן נבחרות לפי התמונה המעובדת בכל צעד.  
**ג. קישור למקור:** [Zhao et al. · DKD, §3](https://arxiv.org/pdf/2203.08679) · [MDistiller · Defaults](https://github.com/megvii-research/mdistiller/blob/master/mdistiller/engine/cfg.py)

### 71. שקף 71:

**א. נושא:** Keep the Remaining Probability  
**ב. תוכן:** בדוגמה עם שתי חלופות מפורטות, המורה מקצה להן 60% ו־25% והתלמיד 48% ו־20%. היחס ביניהן זהה. איגוד יתר החלופות משמר את ההבדל בין 15% אצל המורה ל־32% אצל התלמיד. זו התאמה מוצעת לרכיב החלופות בלבד.  

r_Other = 1 − Σᵢ∈S rᵢ

**מקרא:** S · teacher-selected K alternatives · rᵢ · conditional probability in the model being evaluated · Σ · selected mass · 1 · total mass · r_Other · remaining share.

**ג. קישור למקור:** [Zhao et al. · DKD, §3](https://arxiv.org/pdf/2203.08679) · [MDistiller · DKD code](https://github.com/megvii-research/mdistiller/blob/master/mdistiller/distillers/DKD.py)

### 72. שקף 72:

**א. נושא:** Same Counts, Different Assignment  
**ב. תוכן:** בארבע תמונות מסודרות לפי אנטרופיה מציגים הקצאה 4, 4, 12, 12 מול 12, 4, 4, 12. בשתיהן מפורטות 32 חלופות בסך הכול. ב־DKPP ערבבנו הסתברויות בתוך תמונה. כאן מערבבים רק את ערכי K בין תמונות.  
**ג. קישור למקור:** [Born-Again Networks · Table 2](https://proceedings.mlr.press/v80/furlanello18a/furlanello18a.pdf#page=7) · [Zhao et al. · DKD, §3](https://arxiv.org/pdf/2203.08679)

### 73. שקף 73:

**א. נושא:** Six Runs for the Main Comparison  
**ב. תוכן:** שלושה זוגות ריצות עם אתחול, סדר אצוות ועיבוד תואמים. לכל זרע ערבוב קבוע אחד. משתמשים באותו מורה ובאותו מתכון DKD. בכפוף לזמן נוסיף DKD מלא ולאחריו שמונה חלופות קבועות. זו תוכנית ניסוי ולא תוצאה.  
**ג. קישור למקור:** [MDistiller · Training recipe](https://github.com/megvii-research/mdistiller/blob/master/configs/cifar100/dkd/res32x4_res8x4.yaml) · [MDistiller · Defaults](https://github.com/megvii-research/mdistiller/blob/master/mdistiller/engine/cfg.py) · [MDistiller · DKD code](https://github.com/megvii-research/mdistiller/blob/master/mdistiller/distillers/DKD.py)

### 74. שקף 74:

**א. נושא:** Where Does the Method Help?  
**ב. תוכן:** המדד הראשי הוא ההפרש בדיוק Top-1 בין הקצאה מותאמת למעורבבת. נציג גם NLL ו־ECE. בניתוח משני נבחן חמש קבוצות אנטרופיה לפי ספים שנקבעו מראש באימון. נדווח מספר דוגמאות בכל קבוצה והפרשים בין הזרעים.  
**ג. קישור למקור:** [Guo et al. · Calibration](https://proceedings.mlr.press/v70/guo17a.html) · [Dive into Deep Learning · Information Theory](https://classic.d2l.ai/d2l-en.pdf#page=952)

### 75. שקף 75:

**א. נושא:** What Would Change Our Conclusion?  
**ב. תוכן:** מציגים תבנית ריקה לגרף האימון ולטבלת ההשוואה. יתרון עקבי מול ערבוב יתמוך בכלל ההקצאה. יתרון רק מול K קבוע אינו מבודד התאמה לתמונה. שלוש ריצות לא עקביות ישאירו את השאלה פתוחה. נציג גם תוצאה שלילית.  
**ג. קישור למקור:** [Zhao et al. · DKD, §3](https://arxiv.org/pdf/2203.08679) · [Guo et al. · Calibration](https://proceedings.mlr.press/v70/guo17a.html)

## סיכום וחזרה לשאלה המקורית · 2 דקות

### 76. שקף 76:

**א. נושא:** Beyond the Winning Class  
**ב. תוכן:** חוזרים להצבעה על כלב, זאב ומכונית. מבקשים להסביר מדוע התווית לא הבחינה בין שני התלמידים, איזה מידע נשמר גם אחרי ערבוב ואיזו השוואה תבדוק אם הפירוט הנוסף מועיל. מסיימים לפני חמש דקות השאלות.  
**ג. קישור למקור:** [Hinton et al. · §2](https://arxiv.org/pdf/1503.02531) · [Born-Again Networks · Table 2](https://proceedings.mlr.press/v80/furlanello18a/furlanello18a.pdf#page=7) · [Zhao et al. · DKD, §3](https://arxiv.org/pdf/2203.08679)

לאחר השקף האחרון מוקצות חמש דקות לשאלות. תזמון הפרקים הוא יעד לחזרה.