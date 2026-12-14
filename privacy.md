 # UnivNote Privacy Policy

  Last updated: December 14, 2026

  ## 1. Information We Collect

  UnivNote does not collect identity information such as your name, email address or contacts.

  - No sign-up required
  - The developer does not keep your notes, handwriting or recordings. What you send with AI Credits
    (section 4) passes through a UnivNote relay server on its way to the AI company and is not stored there
  - Data leaves your device only through a feature you turn on yourself (see sections 3 and 4)
  - Only when you use AI Credits (section 4) does a UnivNote server keep a credit balance ledger. The ledger
    is not linked to your name, email address or Apple Account
  - No advertising or analytics SDK used

  ## 2. Data Storage Location

  All documents, handwriting, and images are stored only on the user's device or the user's own
  iCloud account.

  - Local storage: iPad/iPhone internal storage
  - iCloud Drive: When enabled by the user, in the user's own Apple ID iCloud container
  - Text transcribed from a recording (by the AI service you chose, see section 3) is stored only on the device
    that asked for it. It is not uploaded to iCloud and is not included in backups or in notes you send. It is
    removed when you delete the recording or lock the note.

  The UnivNote developer cannot access this data.

  ## 3. AI Services You Choose (My API Keys)

  AI features are off by default. In Settings › AI › My API Keys you can choose an AI service (for example
  Anthropic, OpenAI, Google Gemini, OpenRouter, DeepSeek, or a server on your own computer such as
  Ollama), enter your own API key, and turn on individual features. Nothing is sent until you do.

  - When you turn on a feature, the app shows which service the data goes to and what is sent, and
    asks for your consent. If you switch to another service, every feature is turned off again.
  - Each time you use a feature, only what that feature needs is sent — for example the text of the
    table-of-contents pages, the paragraphs being translated, your question, the selected text and the
    text of the selected pages, images placed on those pages, the transcript of a recording,
    an image of the area you selected with the lasso, the description you write when drawing a cover
    or template (with earlier descriptions and pictures in the same window and, for a cover, the note's
    title), or, for "Use AI", the list of the note's images,
    text boxes and handwriting (with their positions) together with the images and handwriting areas
    the AI picks (handwriting as it looks on screen).
  - A recording's audio is sent only to transcribe it, and only after you turn on "Transcribe Recordings"
    (Settings › AI › Recording). The app shows which service receives the audio and asks for
    this consent separately from the other features. The audio then goes to that service each time you use
    a feature that needs the text of a recording that has not been transcribed on this device yet (for example AI
    Summary Note, Find What I Missed with AI, and asking an AI connected from your Mac to transcribe). A
    recording that has already been transcribed is not sent again. If the service you chose does not accept
    audio, nothing is sent and the app says so. If the service is AI Credits, the audio takes the route in
    section 4.
  - When you ask "Use AI" to do things in the app (covers, templates, pages, notes, folders,
    recordings), the names of the notes and folders in your library and the results of that work
    (including page text and images from other notes, and text transcribed from recordings) are also
    sent. Locked and hidden notes are left out of this list and of this work.
  - When you open "Use AI" from the library, the list of your notes (title, folder path, page count,
    note type, favorite and mistake-note marks, last edited date) and folders (path, number of notes),
    where you are looking, and today's date are sent from the start, along with the text, search
    results and page images of the notes the AI picks; "Last 7 Days" also
    sends your study time for those days (by date, note and folder) and the exam dates set on folders.
    Locked and hidden notes are left out.
  - When you compare a recording with your notes, the transcript is sent together with the recording's
    name, the note's title, the recording's length, the text of the pages you wrote on, and images of
    those whole pages (up to 20, handwriting as it looks on screen). When you create reference links,
    short text excerpts from this note (sentences that mention figures, equations and tables, and the
    lines they point to) are sent.
  - The "Custom Instructions" you write (for all notes and for folders) are sent with every
    "Use AI" request and recording comparison.
  - Pictures you attach to the "Use AI" request field yourself (from Photos or Files, or pasted; up to 10
    per request) are sent with the request you send from that field. They are not sent again with later
    requests and are not saved by the app.
  - "AI Image" for a cover sends the note's title, your description and the page shape to the image
    generation feature of the service you chose.
  - When you use your own API key, requests go directly from your device to the service you chose. They do
    not pass through UnivNote; the developer cannot see them and takes no fee. The service processes the data
    under its own privacy policy and terms, and charges you for usage directly.
  - Your API key is stored only in this device's Keychain. It is not synced to other devices or sent
    anywhere except to that service.

  ## 4. AI Credits

  If you buy credits in Settings › AI › AI Credits, you can use the AI features in section 3 without an API
  key. This is optional. What each feature sends is the same as in section 3; only the route differs.

  - Requests sent with credits (the text and images that go with your question) pass through the UnivNote
    relay server (operated on Cloudflare) and the routing service OpenRouter to the company behind the model
    you chose (OpenAI, Google or Anthropic) or a cloud that runs that model (Microsoft Azure, Amazon Bedrock,
    Google Cloud), and are used only to produce the answer.
  - If you transcribe recordings with credits ("Transcribe Recordings" in section 3, which has its own
    consent), the recording's audio passes through the UnivNote relay server and OpenRouter to Mistral, the
    company that runs the transcription model, and is used only to produce the transcript. The app names
    these recipients when it asks for that consent, and asks again if the company changes. Buying credits
    does not turn this on. If your remaining credits do not cover the length of a recording, none of its
    audio is sent.
  - The relay server does not store or log questions, answers, images, audio or transcripts. We ask the routing service and the
    AI companies to use only routes that do not retain request content and do not use it for training.
    However, with some models, requests flagged by that company's safety systems may be kept by that company
    for a limited time to investigate abuse.
  - To manage your balance, the relay server keeps only the following: a random wallet number created on your
    device, your credit purchase records (Apple transaction number, product, time, refund status), usage
    records for your most recent 100 requests (time, model name, usage — for a transcription, the length of
    the audio — and credits deducted), and your remaining credits.
  - This information is not linked to your name, email address or Apple Account. It is not used for
    advertising or tracking, and it is not sold or shared.
  - The server's operational logs contain only the request type, result code, model name, usage (for a
    transcription, the audio's length and file size) and duration, and are deleted after at most 7 days. Your IP address is not logged.
  - The wallet secret (the key that spends your balance) is kept only in your iCloud Keychain, so devices on
    the same Apple Account share it. The server does not store this secret.
  - When you open Settings › AI, the list of models and prices is fetched from the relay server. That request
    contains no wallet number and no note content.
  - When the status of a purchase changes, for example a refund, Apple notifies the relay server of that
    transaction.
  - Credits never expire, so the ledger is kept for as long as the wallet exists.

  ## 5. System Permissions

  - Photo Library (optional): Used when inserting photos into notes. Read-only access.
  
  ## 6. Payment Information

  In-App Purchase transactions are processed by Apple's App Store. UnivNote cannot access
  payment information (such as card numbers).

  When you buy AI Credits, the transaction information signed by Apple (transaction number, product, time) is
  sent to the relay server and used to add your credits (section 4). It contains no payment method
  information such as card numbers.

  ## 7. Diagnostic Data

  Crash and performance diagnostics collected through iOS standard MetricKit are sent via email
  only with user consent. No automatic transmission.

  ## 8. Child Protection

  UnivNote does not collect data from children under 13 years of age.

  ## 9. Changes

  If this policy changes, it will be posted on this page along with an app update.

  ## 10. Contact
  
  Questions: ryuznro@gmail.com
  
  
  
  
  
  # UnivNote 개인정보 처리방침                                                                             
                                                                                                           
  최종 업데이트: 2026년 12월 14일

  ## 1. 수집하는 정보                                                                                      
   
  UnivNote 는 이름·이메일·연락처 같은 신원 정보를 **수집하지 않습니다**.

  - 회원가입 없음
  - 노트·필기·녹음을 개발자가 보관하지 않음. AI 이용권(4항)으로 보낸 것은 AI 회사로 가는 길에 UnivNote 중계
    서버를 지나가지만 거기 저장되지 않음
  - 사용자가 직접 켠 기능을 통해서만 데이터가 기기 밖으로 나감(3·4항)
  - AI 이용권(4항)을 쓸 때만 UnivNote 서버가 이용권 잔액 장부를 보관함. 이 장부는 이름·이메일·Apple 계정과 연결되지 않음
  - 광고/분석 SDK 미사용
   
  ## 2. 데이터 저장 위치                                                                                   
                                                         
  모든 문서, 필기, 이미지는 사용자 기기 또는 사용자 본인의 iCloud 계정에만 저장됩니다.                     
   
  - 로컬 저장: iPad/iPhone 내부 저장소                                                                     
  - iCloud Drive: 사용자가 토글 활성화 시, 본인 Apple ID 의 iCloud 컨테이너
  - 녹음을 받아쓴 글(사용자가 고른 AI 서비스가 받아씀, 3항)은 받아쓰기를 청한 기기에만 저장되며, iCloud·백업·보낸 노트에 포함되지 않습니다. 녹음을 지우거나 노트를 잠그면 함께 지워집니다.
                                                                                                           
  UnivNote 개발자는 이 데이터에 접근할 수 없습니다.
                                                                                                           
  ## 3. 사용자가 고른 AI 서비스 (내 API 키)

  AI 기능은 기본으로 꺼져 있습니다. 설정 › AI › 내 API 키에서 AI 서비스(예: Anthropic, OpenAI,
  Google Gemini, OpenRouter, DeepSeek, 또는 Ollama 같은 내 컴퓨터의 서버)를 고르고 본인의 API 키를
  넣은 뒤 기능을 하나씩 켤 수 있습니다. 켜기 전에는 아무것도 전송되지 않습니다.

  - 기능을 켤 때 어느 서비스로 무엇이 전송되는지 보여 주고 동의를 받습니다. 다른 서비스로 바꾸면
    모든 기능이 다시 꺼집니다.
  - 기능을 쓸 때마다 그 기능에 필요한 내용만 전송됩니다 — 예: 목차 쪽의 글, 번역할 문단, 질문,
    고른 글과 고른 쪽의 글, 그 쪽에 붙인 그림, 녹음을 받아쓴 글, 올가미로 고른 영역의
    그림, 표지·템플릿을 그릴 때 적은 설명(같은 창의 앞선 설명·받은 그림, 표지면
    노트 제목도), "AI 사용하기"에서는 노트의 그림·글
    상자·손글씨 목록(자리)과 AI 가 고른 그림·손글씨 영역(손글씨는 화면에 보이는 그대로).
  - 녹음의 음성은 받아쓰기 위해서만, 사용자가 "녹음 받아쓰기"(설정 › AI › 녹음)를 켠 뒤에만
    전송됩니다. 켤 때 음성이 어느 서비스로 가는지 보여 주고, 다른 기능과 따로 동의를 받습니다. 그 뒤로는
    이 기기에서 아직 받아쓰지 않은 녹음의 글이 필요한 기능(예: AI 정리 노트, AI로 빠뜨린 것 찾기, Mac 에서
    연결한 AI 에게 받아쓰기를 시킬 때)을 쓸 때마다 그 녹음의 음성이 그 서비스로 전송됩니다. 이미 받아쓴
    녹음은 다시 보내지 않습니다. 고른 서비스가 음성을 받지 않으면 아무것도 보내지 않고 그렇다고 알립니다.
    고른 서비스가 AI 이용권이면 음성은 4항의 길로 갑니다.
  - "AI 사용하기"에 앱 안의 일(표지·템플릿·쪽·노트·폴더·녹음)을 시키면 라이브러리의 노트·폴더 이름과
    그 일의 결과(다른 노트의 쪽 글·그림, 녹음을 받아쓴 글 포함)도 전송됩니다. 잠긴·숨긴 노트는 이 목록과
    일에서 빠집니다.
  - 라이브러리에서 "AI 사용하기"를 열면 처음부터 노트 목록(제목·폴더 경로·쪽 수·노트 종류·즐겨찾기·
    오답노트 표시·마지막으로 고친 날짜)과 폴더 목록(경로·노트 수), 지금 보고 있는 곳, 오늘 날짜가
    전송되고, AI가 고른 노트의 글·검색 결과·쪽 그림도 전송됩니다. "지난 7일 돌아보기"는 그 기간의 공부 시간(날짜·노트·폴더별)과 폴더에 정한 시험일도
    보냅니다. 잠긴·숨긴 노트는 빠집니다.
  - 녹음과 필기를 견줄 때는 받아쓴 글과 함께 녹음 이름·노트 제목·녹음 길이, 필기한 쪽의 글과 그 쪽
    전체의 그림(최대 20장, 손글씨는 화면에 보이는 그대로)이 전송됩니다. 참조 링크를 만들 때는 이 노트의
    그림·식·표를 가리키는 문장과 그 대상 줄의 짧은 글 조각이 전송됩니다.
  - 사용자가 적은 "늘 붙일 말"(모든 노트용·폴더용 지시)은 "AI 사용하기"와 녹음 견주기 요청마다 함께
    전송됩니다.
  - "AI 사용하기" 입력 칸에 사용자가 직접 붙인 그림(사진·파일에서 고르거나 붙여넣은 것, 요청 하나에 최대
    10장)은 그 입력 칸에서 보내는 요청과 함께 전송됩니다. 다음 요청에 다시 보내지 않고 앱에 저장하지도 않습니다.
  - 표지의 "AI 이미지"는 노트 제목·적은 설명·쪽 모양을 고른 서비스의 그림 생성 기능으로 보냅니다.
  - 내 API 키로 쓸 때 요청은 사용자 기기에서 고른 서비스로 바로 갑니다. UnivNote 를 거치지 않으며 개발자는 그 내용을
    볼 수 없고 수수료도 받지 않습니다. 전송된 데이터는 그 서비스의 개인정보 처리방침과 약관에 따라
    처리되고, 요금은 그 서비스가 키 주인에게 직접 청구합니다.
  - API 키는 이 기기의 키체인에만 저장됩니다. 다른 기기와 동기화되지 않고 그 서비스 외에는 어디로도
    전송되지 않습니다.

  ## 4. AI 이용권

  설정 › AI › 이용권에서 크레딧을 사면 API 키 없이 3항의 AI 기능을 쓸 수 있습니다. 선택 기능이며,
  기능마다 무엇이 전송되는지는 3항과 같고 가는 길만 다릅니다.

  - 이용권으로 보낸 요청(질문과 함께 가는 글·그림)은 UnivNote 중계 서버(Cloudflare 에서 운영)와 중개 서비스
    OpenRouter 를 거쳐, 고른 모델의 회사(OpenAI·Google·Anthropic) 또는 그 모델을 운영하는 클라우드(Microsoft
    Azure·Amazon Bedrock·Google Cloud)로 전달되어 답을 만드는 데만 쓰입니다.
  - 이용권으로 녹음을 받아쓰면(3항의 "녹음 받아쓰기" — 따로 동의를 받습니다) 그 녹음의 음성이 UnivNote 중계
    서버와 OpenRouter 를 거쳐 받아쓰기 모델을 운영하는 회사 Mistral 로 전달되어 받아쓴 글을 만드는 데만
    쓰입니다. 동의를 받을 때 이 받는 곳들을 이름으로 보여 주고, 회사가 바뀌면 다시 묻습니다. 이용권을 사는
    것만으로는 켜지지 않습니다. 남은 크레딧이 녹음 길이에 모자라면 그 녹음의 음성은 보내지 않습니다.
  - 중계 서버는 질문·답·그림·음성·받아쓴 글을 저장하거나 기록하지 않습니다. 중개 서비스와 AI 회사에는 요청 내용을 보관하지
    않고 학습에 쓰지 않는 경로만 쓰도록 요청합니다. 다만 일부 모델에서는 그 회사의 안전 장치가 걸러 낸 요청이
    악용 조사를 위해 그 회사에 한동안 보관될 수 있습니다.
  - 잔액을 관리하려고 중계 서버가 보관하는 것은 다음뿐입니다: 기기가 만든 무작위 지갑 번호, 이용권 구입
    기록(Apple 거래 번호·상품·시각·환불 여부), 최근 요청 100건의 사용 기록(시각·모델 이름·사용량 — 받아쓰기는
    음성 길이 — ·차감된 크레딧), 남은 크레딧.
  - 이 정보는 이름·이메일·Apple 계정과 연결되지 않습니다. 광고나 추적에 쓰지 않고, 팔거나 다른 곳에 넘기지
    않습니다.
  - 서버의 운영 기록에는 요청 종류·결과 코드·모델 이름·사용량(받아쓰기는 음성 길이와 파일 크기)·걸린 시간만
    남고 최대 7일 뒤 지워집니다.
    접속 IP 주소는 기록하지 않습니다.
  - 지갑의 비밀(잔액을 쓰는 열쇠)은 사용자의 iCloud 키체인에만 있어 같은 Apple 계정의 기기끼리 이어 씁니다.
    서버는 이 비밀을 저장하지 않습니다.
  - 설정 › AI 화면을 열면 모델과 값 목록을 중계 서버에서 받아 옵니다. 이 요청에는 지갑 번호나 노트 내용이
    들어가지 않습니다.
  - 환불처럼 거래 상태가 바뀌면 Apple 이 그 거래 정보를 중계 서버에 알립니다.
  - 크레딧은 만료되지 않으므로 장부는 지갑이 있는 동안 보관합니다.

  ## 5. 시스템 권한
   
  - **사진 라이브러리** (선택): 노트에 사진 삽입 시 사용. 읽기 전용.                                       
                                                         
  ## 6. 결제 정보

  In-App Purchase 결제는 Apple의 App Store가 처리합니다. UnivNote는 결제 정보(카드 번호   
  등)에 접근할 수 없습니다.
                                                                                                           
  AI 이용권을 사면 Apple 이 서명한 거래 정보(거래 번호·상품·시각)가 중계 서버로 전송되어 크레딧을 넣는 데
  쓰입니다(4항). 여기에 카드 번호 같은 결제 수단 정보는 들어 있지 않습니다.

  ## 7. 진단 데이터

  iOS 표준 MetricKit으로 수집된 크래시/성능 진단은 사용자 동의 시에만 이메일로 전송됩니다. 자동 전송 없음. 
   
  ## 8. 어린이 보호
                                                         
  UnivNote는 13세 미만 어린이를 대상으로 데이터를 수집하지 않습니다.                                       
   
  ## 9. 변경 사항
                                                         
  본 방침이 변경되면 앱 업데이트와 함께 본 페이지에 게시합니다.                                            
   
  ## 10. 문의
                                                         
  질문 사항: ryuznro@gmail.com
