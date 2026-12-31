<div dir="rtl">

# 3 מודלים, כיסא אחד: כל הבקשות מהסרטון

בסרטון לקחנו סרטון אמיתי על בניית כיסא, ושלושה מודלי וידאו המשיכו אותו בחמישה מקומות: Muse Video 2, Kling 4.5 ו-Seedance 2.6. כאן נמצאות כל הבקשות, מילה במילה, וקובץ הכללים. הסרטון הוא בחסות Higgsfield.

**הרעיון במשפט אחד:** נותנים למודל פריים אמיתי מהסרטון ותיאור במילים, והוא ממשיך משם.

## מה צריך

- חשבון ב-Higgsfield, עם מנוי. בתוכנית החינמית אין קרדיטים. הקישור נמצא בתיאור של הסרטון, בשורה הראשונה.
- חשבון ב-Claude. בשביל הלשונית Code באפליקציה צריך מנוי בתשלום, שמתחיל בעשרים דולר בחודש (נבדק ב-29.12.2026). בתוכנית החינמית החיבור עובד בצ'אט הרגיל, בלי הגישה לקבצים שלכם.
- מחשב, עם האפליקציה של Claude: https://claude.com/download

## החיבור, פעם אחת

1. נכנסים לאתר של Claude, ובתפריט בוחרים `Plugins`.
2. לוחצים על `Add`, ואז על `Add custom connector`.
3. בשדה `Server URL` מדביקים את הכתובת הזו:

</div>


```text
https://mcp.higgsfield.ai/mcp
```

<div dir="rtl">

4. לוחצים על `Continue`, ואז על `Add`.
5. נכנסים לחשבון של Higgsfield, ומאשרים ל-Claude להשתמש בו.

## התיקייה וקובץ הכללים

1. פותחים תיקייה חדשה, ושמים בה את הסרטון שלכם.
2. מורידים לתוכה את הקובץ [CLAUDE.md](CLAUDE.md). Claude קורא אותו בתחילת כל שיחה.
3. באפליקציה של Claude עוברים ללשונית Code, ובוחרים את התיקייה.

שני הכללים בקובץ: קודם Claude בודק כמה זה עולה היום, אומר לכם, ומחכה לאישור. ואם וידאו מתעכב או נכשל, הוא לא מתחיל אותו שוב לבד.

## סצנה אחת, מההתחלה ועד הסוף

**1. מוציאים פריים מהסרטון.** אם חסרה ל-Claude תוכנה בשביל זה, הוא יגיד לכם ויבקש אישור להתקין.

</div>


```text
תוציא לי פריים אחד מתוך router.mp4, כשהיד שלי מחזיקה את הקרש, ותשמור אותו בתיקייה בשם router.png
```

<div dir="rtl">

**2. משנים בתמונה דבר אחד.** תמונה עולה פחות מקרדיט אחד, אז את התיקונים עושים כאן, ולא בווידאו. את התמונה החדשה שומרים בשם `router-walnut.png`. זו הבקשה שנתנו ל-Nano Banana 3:

</div>


```text
Edit this real photo of a router table. Change only the piece of wood under the hand. Instead of the end of a pale pine slat there is one long, plain, perfectly straight slat of dark African walnut, a warm rich brown with darker streaks. It has exactly the same thickness, the same breadth, the same height on the table and the same direction as the pine slat in the photo, and it runs in one piece through the whole picture, from the left border to the right border, behind the small bit: also to the left of the bit, where the pine slat ended, the walnut slat now lies on the table. The slat has two faces that we see: its flat top, and its flat front side. The edge between them is one single straight sharp line from the left border to the right border. The slat looks the same on both sides of the bit: no step, no notch, no joint, no second line and no change of its height anywhere. The small steel bit with its silver bearing stands in front of it and touches the front side low down, at the table. A little fine brown dust lies close to the bit. Everything else stays exactly as it is in the photo: the hand whose four fingers press on the slat, in the same place and the same size, the skin and the nails, the clear router plate with its round holes, the smooth white dust on the table, the rail behind, the soft cool daylight, the colours, the blur, the camera and the framing. Photorealistic, no text, no logos, no marks.
```

<div dir="rtl">

**3. מבקשים וידאו.** כותבים איזו תמונה, כמה שניות, איזה מודל, ומה קורה בסצנה. בסרטון ביקשנו את זה משלושת המודלים, בשביל ההשוואה. אתם תבקשו ממודל אחד. למשל:

</div>


```text
קח את router-walnut.png, ותיצור ממנה וידאו של 5 שניות ב-Muse Video 2, בדיוק לפי התיאור הזה:

The video starts exactly with the given picture. The hand presses the walnut slat flat on the router table and slides it steadily to the right, past the small spinning bit. The hand and the slat move together, as one. The bit stays in its place, spins very fast and rounds the lower edge of the slat, and fine brown dust flies off to the left. The slat stays straight and equally thick. The camera does not move. One continuous shot, no cuts. Photorealistic, real weight, real shadows, natural colours, no text.
```

<div dir="rtl">

עכשיו Claude אומר כמה זה עולה, ומחכה. אם המחיר בסדר, כותבים לו: `מאשר`.

**4. מכניסים את הסצנה לסרטון.** את הווידאו החדש שומרים בתיקייה בשם `router-walnut.mp4`, ואז:

</div>


```text
תכניס את router-walnut.mp4 מיד אחרי router.mp4, ותשמור הכל כסרטון אחד בשם together.mp4
```

<div dir="rtl">

## חמש הסצנות

כל בקשה נשלחה לשלושת המודלים עם אותן תמונות, אותן מילים ואותו אורך, וניסיון אחד לכל מודל.

### 1. המסור: 8 שניות, שתי תמונות

התמונה הראשונה היא פריים מתוך הצילום האמיתי, מהרגע שבו הקרש מגיע ללהב. את השנייה יצר Nano Banana 3, משרטוט ומשלוש תמונות אמיתיות של אותו מסור:

</div>


```text
A real photograph of a table saw at work, taken straight from above. The first picture is only a drawn plan: keep its layout and its framing exactly, every part in the same place, with the same size and the same angle. The other three pictures are real photos of this very saw, this wood and this light: the second shows the saw from above, the third and the fourth show this same cut from the side. Turn the plan into a photo by the same camera in the same minute. From top to bottom: a pale plywood sled. On it two pale pine boards, one exactly on top of the other, turned a little, held down by a steel clamp with an orange plastic pad. Their fresh, straight cut edge runs along the blade. Then the narrow black slot with the spinning blade, seen from above only as a thin blurred grey line without teeth, and the thin black knife at its left end. Then the yellow plate with its rounded right end and small round holes. On the yellow plate, just clear of the blade, lie the two thin wedges that were just cut off, one on the other, their wide ends to the left and their points to the right. At the bottom the scratched blue-grey metal table. Fine pale sawdust lies round the blade and on the table. Photorealistic, soft daylight, the muted colours of the three real photos, real wood grain, a little softness from the lens. No people, no hands, no writing, no logos, nothing drawn.
```

<div dir="rtl">

הבקשה לווידאו:

</div>


```text
The video starts exactly with the first picture and ends exactly with the second. A table saw, seen from very close. The blade spins at full speed all the time, so fast that no teeth are seen. Two pale pine boards lie one on top of the other, clamped on a plywood sled, and the sled pushes them slowly and steadily along the blade, to the left. For the first two seconds the camera holds almost still, and we see the blade go into the wood while fine pale sawdust flies. Then the camera lifts off and rises in one slow, smooth arc over the saw, tilting down more and more, until it looks straight down on the blade from above. The boards keep sliding to the left all the time, and the blade keeps cutting. From above we see the cut being finished: the blade comes out at the pencil mark, the thin cut-off wedge comes free from both boards and settles on the yellow plate beside the blade, and the boards stop. For the last second the camera rests above the saw. The boards stay two straight, solid boards with the same grain and the same thickness. The blade, the black knife and the yellow plate stay in their place. No people, no hands. One continuous shot, no cuts. Photorealistic, real weight, real shadows, natural colours, no text.
```

<div dir="rtl">

### 2. הראוטר: 5 שניות, תמונה אחת

שתי הבקשות נמצאות למעלה.

### 3. הריסוס, לתוך העץ: 7 שניות, תמונה אחת

התמונה היחידה היא פריים אמיתי מהסרטון, מהקטע שבו אני כבר עומד מימין. את ההמשך מתארים במילים. הבקשה לווידאו:

</div>


```text
The video starts exactly with the given picture. A man with a respirator mask stands on the right, bends down and sprays clear lacquer from a can with a black pistol grip to the left, onto the front of a folding wooden chair; a fine white mist flies from the nozzle to the left the whole time. The camera moves off at once in one smooth, unbroken curve: it swings to the right and in close, to the side where the can is, so that the man, his hand and the can slide out of the picture at the right edge and do not come back. From there, from the right, it flies to the left together with the mist, straight to the front of the backrest. It never stops: before the third second one dark walnut slat of the backrest fills the picture, and the mist still comes in from the right edge. For the next two seconds tiny clear drops of the spray sprinkle onto the wood, shine as small beads, spread and sink in, and where they sink in the wood turns darker and its grain comes out. Then the camera goes on forward, through the surface and into the wood itself, between its long brown fibres. There the clear, honey-coloured lacquer flows into the narrow gaps, clings to the fibres and stays caught between them, and soft light shines through it. The last two seconds are all inside the wood, and the video ends there. The chair stands still, with the same slats, the same shape and the same colours. There is only one man, one hand with the can and one can, and nothing is written on it. The close part is macro photography of real wood, with a shallow depth of field. One continuous shot, no cuts. Photorealistic, real weight, real shadows, natural colours, no text.
```

<div dir="rtl">

**הפריים כבר צריך להתאים לתנועה.** כאן המצלמה נכנסת מימין, אז בחרנו פריים שבו גם הספריי כבר נמצא מימין. אם הוא בצד השני, המודל חייב להמציא עוד יד עם ספריי.

</div>

<div dir="rtl">

### 4. הגינה, תנועה אחת במקום קאט: 5 שניות, שתי תמונות

שתי התמונות אמיתיות: אחת מהסוף של הצילום הקרוב, ואחת מההתחלה של הצילום בגינה.

</div>


```text
The video starts with the first picture and ends with the second. The camera is already moving when the video starts: it glides slowly forward, very close over the wooden slats of a chair, and it never stops. The same slow glide goes on for a moment, then the camera lifts off the wood, moves back and down in one smooth curve through the garden, and the whole chair comes into view in the low golden sun. It slows down softly and comes to rest low over the grass, exactly on the second picture. The chair itself stands still and never changes: six slats on its back, dark and pale in turn. No people. One continuous shot, no cuts. Photorealistic, real weight, real shadows, natural colours, no text.
```

<div dir="rtl">

### 5. הסלון והחתול: 10 שניות, שתי תמונות

את התמונה הראשונה יצר Nano Banana 3 בשני צעדים. קודם הכיסא מהגינה עבר לסלון:

</div>


```text
Change the reference photo: the same wooden chair stands in the same place, but the garden around it has become a warm living room on a winter evening. The chair stands on a thick woven rug on a wooden floor. Behind it on the left a stone fireplace with a real fire and a tall bookshelf, on the right a floor lamp with a linen shade and a big window with blue evening light and the dark trees of the garden outside. A ginger cat sleeps curled up on the seat of the chair. The light of the fire and of the lamp falls warm on the dark walnut and the pale pine. The room behind is softly out of focus. Keep the chair exactly as it is in the reference photo: the same shape, the same number and order of dark and pale slats, the same place in the picture, the same size and angle, the same camera position, lens and framing. Photorealistic, natural colours, no people, no text, no logos.
```

<div dir="rtl">

ואז החתול יצא מהתמונה, כדי שהוא ייכנס בווידאו:

</div>


```text
Edit the reference photo: take the cat away, the seat of the chair is empty and all its slats are seen. Change nothing else at all: the same chair, the same room, the same fire, the same lamp, the same light, the same colours, the same camera position and framing. Photorealistic, natural colours, no people, no hands, no text, no logos.
```

<div dir="rtl">

את התמונה האחרונה, מהצד השני, יצר GPT Image 2.6 Flare:

</div>


```text
The same living room, the same winter evening and the same ginger cat as in the first reference photo, but the camera now stands beside the fireplace, close to the chair, and looks back over the rug into the room. The wooden chair is seen from its other side, exactly as in the second reference photo: the seat points to the right and a little towards the camera, the back leans to the left, six slats in the back, dark walnut and pale pine in turn with a dark one on top, the same crossed legs. The cat lies curled up on the seat, chin on its paws, eyes almost closed, its face towards the fire. The fire itself is out of the picture, on the camera's side; its warm, living light falls on the cat's face and on the near side of the chair. Behind, far out of focus, the floor lamp, the window with the blue evening and snow, and a sofa with a woollen blanket. Close shot: the chair and the cat fill most of the picture. Shallow depth of field, very calm, real fur, real wood. Photorealistic, natural colours, no people, no text, no logos.
```

<div dir="rtl">

הבקשה לווידאו:

</div>


```text
The video starts with the first picture and ends with the second. A warm living room on a winter evening. The camera glides slowly in a half circle around the wooden chair, close to it, until it stands beside the fireplace and sees the chair from its other side. On the way a ginger cat comes in, jumps up on the seat, turns around once and curls up to sleep. The fire flickers and lights the cat and the wood. The chair itself never moves and never changes. No people. One continuous shot, no cuts. Photorealistic, real weight, real shadows, natural colours, no text.
```

<div dir="rtl">

## מה למדנו

- **שתי תמונות צריכות להסכים.** במסור, הזרוע של המלחציים פנתה שמאלה בתמונה אחת וימינה בשנייה. כל מודל היה צריך להמציא איך היא עוברת.
- **את התיקונים עושים בתמונה.** היא עולה פחות מקרדיט אחד.
- **וידאו של AI שופטים כשהוא זז.** תמונה קפואה מראה טעויות שבתנועה כמעט לא רואים.
- **מאריכים באותה שיטה:** הפריים האחרון של הווידאו הוא הפריים הראשון של הבא.
- **מתחילים במודל הזול.** אם התוצאה לא מספיק טובה, מנסים את אותה בקשה במודל אחר.

## כמה זה עלה

המחירים מ-29.12.2026. באתר של Higgsfield הייתה אז הנחה על Muse Video 2 ועל Kling 4.5, עד 3.1.2027, ועל Seedance 2.6 לא. אז ההשוואה במחיר לא לגמרי הוגנת כלפיו, והמחירים כאן הם לא אינדיקציה לתמיד: תמיד תבדקו את המחיר של היום.

| | Muse Video 2 | Kling 4.5 | Seedance 2.6 |
|---|---|---|---|
| קרדיטים לשנייה | 1 | 2.5 | 7 |
| הרזולוציה שקיבלנו | 720p | 1080p | 720p |
| כל חמש הסצנות (35 שניות) | 35 | 87.5 | 245 |
| כמה חיכינו לכל החמש, ביחד | 4:18 דקות | 20:29 דקות | 20:21 דקות |
| ההנחה באותו יום | 64% | 68% | אין |

ולפי סצנה, קרדיטים וזמן המתנה (דקות:שניות). המודל שנכנס לסרטון מודגש:

| | Muse | Kling | Seedance |
|---|---|---|---|
| המסור, 8 שניות | **8 · 0:47** | 20 · 3:47 | 56 · 6:06 |
| הראוטר, 5 שניות | **5 · 0:46** | 12.5 · 3:07 | 35 · 3:30 |
| הריסוס, 7 שניות | **7 · 1:02** | 17.5 · 6:39 | 49 · 3:37 |
| הגינה, 5 שניות | **5 · 0:45** | 12.5 · 2:57 | 35 · 3:15 |
| הסלון, 10 שניות | 10 · 0:58 | 25 · 3:59 | **70 · 3:53** |

## גילוי נאות

הסרטון הוא בחסות Higgsfield. הסצנות החדשות נוצרו ב-AI.

</div>
