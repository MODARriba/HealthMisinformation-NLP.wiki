ClaimCheck AI (HealthClaimBERT) 

1. Project Overview & Problem Solved
The Problem

Health misinformation spreads rapidly on social media, WhatsApp groups, blogs, and video platforms. False claims about cancer cures, vaccines, diet trends, and viral outbreaks can cause real physical harm.

Most existing fact-checking tools have two main issues:

They are too slow: Human fact-checkers take hours or days to write debunking articles.
They are black boxes: Simple AI checkers just say "True" or "False" without showing the user scientific studies or explaining why the decision was made.
The Solution

ClaimCheck AI is an open-source clinical natural language processing (NLP) system. It gives real-time, explainable risk assessments for health claims found in text, web articles, screenshots, and video transcripts.

Instead of relying on a single AI model, it runs an ensemble of biomedical transformer models (fine-tuned on clinical literature like PubMedBERT and BioLinkBERT) alongside live scientific retrieval from NCBI PubMed and Google Fact Check.

2. Core Features (How It Works)
Multi-Model Consensus: Every claim is evaluated by multiple models at the same time. The app shows how many models agreed and gives an overall confidence score.
Explainability (XAI):
Word-Level Attribution: Highlights the exact trigger words that made a claim look suspicious.
Article Heatmap: Colors full articles sentence-by-sentence (Green = Reliable, Red = Flagged, Yellow = Inconclusive).
Live Evidence Retrieval: Automatically queries the NCBI PubMed API to find peer-reviewed studies and DOI links matching the claim.
Domain Trust Scoring: Checks if an article comes from an established health organization (CDC, WHO, Mayo Clinic, NIH) or an unverified blog.
Multimodal Ingestion:
Image / Screenshot OCR: Extracts text from social media flyers or WhatsApp screenshots.
Video Auditing: Splits video dialogue into timestamped chunks with clickable jump links (▶ 01:15) and generates an exportable PDF report.
3. Features Not Working or Current Limitations

Here is an honest breakdown of the features that are currently not working, partially working, or have known bottlenecks in the web application:

1. Direct YouTube Auto-Fetch on Cloud Servers (Hugging Face)
What is not working: When you paste a YouTube link on the cloud website (modear-healthclaimbert.hf.space) and click "Audit Video", it often fails with an SSL/network error or bot detection error.
Why this happens: YouTube actively blocks cloud datacenter IP addresses (like Hugging Face and AWS) to prevent automated scraping. In addition, many video creators turn off closed captions completely, meaning no subtitles exist on YouTube's servers to download.
Current status / Workaround:
Direct URL scraping works reliably on a personal computer (residential IP), but fails on the cloud server.
Workaround built into the app: Use the "Paste Transcript / Subtitles" tab, click "Load COVID News Sample", or click the "Auto-Audit Spoken Claims (AI Fallback)" button.
2. No Direct Audio/Video File Upload (Whisper Speech-to-Text)
What is not working: The app cannot currently accept raw .mp3, .wav, or .mp4 video files to transcribe speech from scratch.
Why: Running large Speech-to-Text models (like OpenAI Whisper) on a free-tier CPU server causes the app to run out of memory or take several minutes per video.
Current status: The app currently audits text transcripts rather than raw audio streams.
3. Server-Side PyTesseract OCR on Cloud Linux Containers
What is not working: On some cloud deployments, backend Python pytesseract can fail if the Linux system package (tesseract-ocr) is not installed in the Docker container.
Why: Python's pytesseract library is only a wrapper; it requires the underlying C++ Tesseract engine installed on the operating system.
Current status / Workaround: We added an In-Browser OCR widget (Tesseract.js) that runs 100% inside your web browser using JavaScript, completely bypassing the server limitation.
4. Slowness on Very Long Articles (CPU Limitation)
What is not working / Slow: If a user pastes a massive 5,000-word article, processing every sentence through 4 transformer models on a free CPU can take over 60 seconds or cause a browser timeout.
Why: Hugging Face Spaces free tier uses basic shared CPUs without a dedicated GPU.
Current status / Workaround: We added batch processing and capped article audits to the top 25–30 sentences with deduplication so the app finishes in under 5 seconds.
5. PubMed & Google Fact Check API Rate Limits
What can fail: Occasionally, the "PubMed Scientific Literature" or "Google Fact Check" cards show no results or take a few seconds to load.
Why: These depend on free external public APIs (NCBI E-utilities and Google Tools). If their servers are busy or rate-limit the request, the API calls fail silently without crashing the app.
Current status: The AI classification still works even if the external literature search returns empty.
6. Edge Cases with Brand New Medical Discoveries
Limitation: If a medical discovery happened very recently (after the models were trained), the static neural network weights might not know about it.
Current status / Workaround: We added an "Inconclusive / Gray Area" band (45%–55% confidence) so the system does not give an overconfident True/False on uncertain claims.
4. Technology Stack