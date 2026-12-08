# AIToolSathi PDF Editor Backend Demo v0.1.0

यह अलग Render test service है। इसे मुख्य PDF compression backend या OCR backend में merge न करें।

## अभी उपलब्ध API
- `GET /health` — service/dependency check
- `POST /pdf-editor-export` — browser editor से मिले edited PDF को validate और structurally re-save करता है; pages को image में rasterize नहीं करता
- `POST /pdf-pages` — `extract`, `delete`, `rotate` operations (1-based page numbers)

### `/pdf-pages` में pages कैसे भरें
Swagger (`/docs`) में `pages` एक string field है। इसमें इनमें से कोई format दें:
- एक page: `[1]` या `1`
- कई pages: `[1,2]` या `1,2`
- `rotate` में सभी pages घुमाने हों तो `pages` खाली छोड़ सकते हैं।
`extract` और `delete` में कम-से-कम एक page देना जरूरी है। Delete करते समय कम-से-कम एक page PDF में बचना चाहिए।

## महत्वपूर्ण सीमा
PDF Editor का मौजूदा browser UI text/image/crop/adjust edits बनाता है और फिर `/pdf-editor-export` पर भेजता है। यह demo उन visual edits को खुद create नहीं करता। पुराने PDF text को उसी font/layout में बदलने की server-side सुविधा भी इसमें नहीं है। वह अलग engineering task है और scanned PDFs में exact original font recovery की गारंटी नहीं होती।

## Render पर टेस्ट
1. इस folder की सभी files नई GitHub repository `aitoolsathi-pdf-editor-backend` के root में upload करें।
2. Render में New → Blueprint चुनकर repository connect करें।
3. Deploy के बाद `/health` खोलें; `status: ok` दिखना चाहिए।
4. `/docs` में `POST /pdf-editor-export` पर test PDF upload करें। PDF response download होकर खुलना चाहिए।
5. `/pdf-pages` में `extract` या `rotate` test करें। Delete test में कम-से-कम एक page बचना चाहिए।

## Limits
Demo upload limit 50 MB है। Render Free service idle होने पर sleep कर सकती है। यह अभी production website से connected नहीं है।
