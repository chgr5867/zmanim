# הנחיות לסשנים בריפו

אתר סטטי (PWA) בלי שלב התקנה ובלי תלויות. פירוט המבנה והיכולות ב-[README.md](README.md).

## האתר החי

https://chgr5867.github.io/zmanim/ (GitHub Pages, מתעדכן אחרי מיזוג ל-`main`).

לוח הקיר: https://chgr5867.github.io/zmanim/dashboard.html

בדיקה שפריסה עלתה — להשוות את גרסת המטמון באתר החי לזו שבריפו:

```bash
curl -s https://chgr5867.github.io/zmanim/sw.js | grep -o "CACHE_NAME *= *[^;]*"
grep -o "CACHE_NAME *= *[^;]*" sw.js
```

## בדיקות והרצה מקומית

```bash
node tests/run-tests.mjs          # בדיקות מנוע החישוב
python3 -m http.server 8123       # האתר ב-http://localhost:8123
```

## לפני סיום שינוי

אחרי שינוי בקובצי האתר להריץ `node tools/bump-version.mjs` (מעלה את גרסת המטמון ב-`sw.js` ובפרמטרי `?v=`).
