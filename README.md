<br>

<p align="center">
<img src="https://github.com/user-attachments/assets/834d2ff8-d92b-4953-bc7d-82360bf1353b"  width="140px" alt="SolarC Logo" />
</p>

<h1 align="center">SolarC</h1>

<br>

<br>
SolarC is an AI-driven solution designed to enhance healthcare accessibility for underserved rural communities and elderly individuals. It provides comprehensive skin health management, empowering users with accessible diagnostics, proactive sun protection, and seamless telemedicine.

농촌·고령층 사용자의 피부 건강 정보 접근을 돕는 AI 앱입니다.
피부 이미지 분류, Gemini 기반 챗봇, 주변 의료기관 탐색, 영상통화를 하나의 앱 흐름으로 연결했습니다.

> 이 앱은 정보 접근을 돕기 위한 것으로, 의료 진단을 대신하지 않습니다.

- GDG 프로젝트 (2024.09 – 2025.09), 4인 팀
- 원래 팀 저장소: [Solutionchallenge-SolarC](https://github.com/Solutionchallenge-SolarC)
- 이 저장소는 팀 저장소의 프런트엔드·백엔드·AI 코드를 한곳에 모은 것입니다. 커밋 기록은 원본 그대로 옮겼습니다.

## 📱 Screens
| Home Screen | Home Screen | Home Screen |
|:------------:|:-----------:|:-----------:|
| <img src="https://github.com/user-attachments/assets/672b1a38-20bf-4eb9-9e35-c403110506db" width="200" /> | <img src="https://github.com/user-attachments/assets/3c3cffd8-b5a5-4516-9e15-210a3f9e7962" width="200" /> | <img src="https://github.com/user-attachments/assets/891683d3-9175-4567-8c6a-d3e20d915782" width="200" /> |



## 🌻 Purpose
- Promote Early Intervention: Detect skin issues early with AI-powered analysis.
- Enable Comprehensive Skin Wellness: Track skin health over time and manage UV exposure.
- Improve Healthcare Accessibility: Offer telemedicine and hospital recommendations for remote users.

  
## 🔑 Key Features
### 📷 AI-Powered Skin Condition Identification
- EfficientNetB0 model analyzes skin images for condition detection.
### :dependabot: Interactive Chatbot with Questionnaire
- Personalized guidance based on user responses.
### 🔈 Voice Guidance
- Text-to-speech and speech-to-text for elderly users.
### 🏥 Hospital Search & Telemedicine Integration
- Seamlessly connects users with nearby hospitals and healthcare professionals via Jitsi Meet.
### 😎 UV Exposure Management
- Provides real-time UV index data and personalized warnings for sun protection.

## 📊 Model Training Data

For training the AI-powered skin condition analysis model, we use the **HAM10000** dataset, which consists of three key files:

1. **HAM10000_images_part_1** and **HAM10000_images_part_2**:  
   These files contain a large collection of skin lesion images. The images represent various dermatological conditions and are used to train the model for skin condition identification.

2. **HAM10000_metadata**:  
   This file contains metadata corresponding to the images in the above parts. The metadata includes the following information:
   - **Skin Condition**: Labels for different types of skin conditions (e.g., melanoma, basal cell carcinoma, etc.).
   - **Age**: The age of the individual who provided the skin image.
   - **Gender**: The gender of the individual.
   - **Location**: The geographical location where the image was taken or where the individual resides.

Due to the size of the dataset, these files are not hosted on GitHub. However, you can access the dataset by visiting [HAM10000 dataset repository](https://www.kaggle.com/datasets/). Please ensure proper usage and citation when working with the dataset.

This data is used to train the **EfficientNetB0** model to detect skin conditions accurately and offer personalized insights for users.


## 📱 How to run our app service
- [SolarC apk download link](https://drive.google.com/drive/folders/1pzuCWMWWPgkRfc13wPaOTt-7bwnggEbE?usp=sharing)
- Install the apk file on your android smartphone.

## 폴더 구성

| 폴더 | 내용 |
| --- | --- |
| [`fe/`](fe) | Flutter 앱 (화면, 촬영 → 결과 확인 → 챗봇 → 병원 찾기·영상통화) |
| [`be/`](be) | 백엔드 서버 (이미지 → 분류 모델 연결, 챗봇, 주변 의료기관 탐색) |
| [`ai/`](ai) | 피부 이미지 분류 모델 학습·예측 코드 |

## 사용 흐름

```text
피부 사진 촬영 → 분류 결과 확인(참고 정보) → 챗봇에 질문 → 주변 의료기관 찾기 · 영상통화
```

## 내 역할 (김서연)

- 팀원이 디자인한 화면을 Flutter로 구현 (Flutter는 이 프로젝트에서 새로 학습)
- 백엔드: 앱에서 받은 이미지를 분류 모델에 전달하고 결과를 화면으로 돌려주는 연결
- Gemini 챗봇을 앱에 연동
- 지도 기반 주변 의료기관 탐색, Jitsi 영상통화 연결

화면 디자인, 챗봇 개발, 분류 모델 학습은 다른 팀원이 맡았습니다.
