# תחום תכנון מנחל - רשות ניקוז שקמה בשור

כלי מפה לבחירת מקטע נחל משכבת הנחלים של הרשות, יצירת באפר והפקת
- פוליגון SHP ב-ITM (פוליגון בלבד)
- פוליגון DXF לאוטוקאד בשכבת GVUL
- תרשים סביבה PDF על רקע תצ"א, עם נחלים, יישובים, כבישים ומפעלי ניקוז

## העלאה ל-GitHub Pages

1. בחשבון tomerby12-besor ליצור מאגר חדש בשם Besor-Nahal-Buffer (Public)
2. Add file > Upload files ולגרור את כל התוכן של התיקייה הזו (index.html, logo.png, README.md והתיקיות lib ו-data)
3. Commit changes
4. Settings > Pages > Branch main, תיקייה root > Save
5. אחרי דקה הכלי זמין בכתובת https://tomerby12-besor.github.io/Besor-Nahal-Buffer/

## מקורות נתונים

- נחלים - shikma_besor_streams (שכבת הנחלים של הרשות, ITM), מפושטת ל-0.8 מ' ומחולקת לאריחים של 10 ק"מ בתיקייה data/t
- שמות נחלים, יישובים וכבישים - OpenStreetMap מתוך תיקיית ה-GIS של הרשות
- רקע - Esri World Imagery
- מפעלי ניקוז מוכרזים - אפשר להוסיף קובץ data/plans.json, או לטעון SHP/GeoJSON מתוך הכלי

## DWG

lib/dxf2dwg.wasm הוא LibreDWG (רישיון GPLv3) מקומפל ל-WebAssembly. lib/wasi הוא browser_wasi_shim (MIT/Apache).
