# AIToolSathi PDF Editor Backend Demo v0.1.2

यह अलग PDF Editor demo backend है। OCR और PDF Compress backend इससे अलग हैं; उन्हें बदलने की जरूरत नहीं है।

## v0.1.2 में सुधार
- `pages` को `[1]`, `[1,2]`, `1` या `1,2` रूप में स्वीकार करता है।
- Delete अब नई PDF बनाता है जिसमें चुने गए पेज छोड़कर बाकी पेज क्रम में रखे जाते हैं।
- Response headers में `X-Input-Page-Count`, `X-Page-Count` और delete के लिए `X-Deleted-Pages` देता है।
- Extract, Delete, Rotate और PDF Editor Export endpoints उपलब्ध हैं।

## Deploy
GitHub repository के root में `Dockerfile`, `main.py`, `requirements.txt`, `render.yaml` और `README_HI.md` रखें। Render पर deploy करें।

## Test
`/health` पर status `ok` देखें। `/docs` में `/pdf-pages` चुनें। वास्तविक PDF upload करें।
- Delete: operation `delete`, pages `[1]`, rotation खाली। 3-page PDF में output 2 pages होना चाहिए।
- Extract: operation `extract`, pages `[2]`, rotation खाली। Output 1 page होना चाहिए।
- Rotate: operation `rotate`, pages `[1]`, rotation `90`। Output page count input के बराबर होना चाहिए।

Response headers में `X-Input-Page-Count` और `X-Page-Count` की तुलना करें। Delete test में 3 और 2 दिखना चाहिए।
