# ClaimCheck AI — Project Wiki
## 1. Problem & Purpose

False health advice spreads quickly across social media and messaging apps, leading to dangerous self-medication and vaccine hesitancy. Most fact-checking is either too slow or acts like a black box without evidence.

ClaimCheck AI is an open-source clinical NLP tool that detects medical misinformation in text, web articles, screenshots, and video transcripts. It combines an ensemble of biomedical transformer models (PubMedBERT, BioLinkBERT, RoBERTa) with live peer-reviewed evidence from the NCBI PubMed API.

## 2. Core Features
Multi-Model Consensus: Evaluates claims across multiple clinical models to show agreement and confidence.
Explainable AI (XAI): Highlights misleading trigger words and color-codes full web articles in a visual heatmap.
Live Evidence Search: Queries NCBI PubMed and Google Fact Check for matching scientific papers and DOI links.
Multimodal Scanner: Audits text extracted from social media images and YouTube transcripts with clickable timestamp links.
3. Features Not Working & Current Limits

Direct YouTube Link Scraping on Cloud Servers:

Issue: Pasting a YouTube link on the cloud website often fails with a bot-detection or SSL error.
Why: YouTube blocks cloud hosting IPs (Hugging Face / AWS), and many creators turn off subtitles completely.
Workaround: Use the "Paste Transcript" tab, click "Load COVID News Sample", or use the "AI Fallback" button.

No Direct Audio File Upload (Whisper):

Cannot upload raw .mp3 or .mp4 files for speech-to-text due to CPU memory limits on the free cloud tier. It requires text transcripts.

Backend Server OCR:

Server-side Python pytesseract can fail on cloud Linux containers if system packages are missing. The app includes an In-Browser OCR (Tesseract.js) tool to bypass this.

External API Timeouts:

Live PubMed and Google Fact Check searches can occasionally be slow or return empty results due to public API rate limits.

Article Length Capped for Speed:

Long articles (over 1,000 words) take too long on free CPUs, so analysis is limited to the top 30 key sentences to prevent timeouts.