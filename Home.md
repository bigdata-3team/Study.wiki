### 1. 현재 음성 합성의 기술 수준 

- 구글 음성합성: https://cloud.google.com/text-to-speech?hl=ko

- 네오사피엔스: http://neosapience.com/

  - 타입캐스트: https://typecast.ai/

- 네이버클로바: 

  - 뉴럴 음성합성: https://clova.ai/voice




### 2. 음성 합성 기술의 워크 플로우

- 발표 자료 포함

- 운율: 음색(?) + 발성(고유 스타일) 내재 

--> 찾아내서   https://ko.wikipedia.org/wiki/%EC%9A%B4%EC%9C%A8_(%EC%96%B8%EC%96%B4%ED%95%99)




### 3. 네오 사피엔스 기술의 핵심

- 관련 연구 모음 링크: http://neosapience.com/research/

  - Multi-Speaker Tacotron 2 : https://arxiv.org/abs/1811.09364

- **Tacotron2**

  - 설명

    - End-to-End 방식 스펙트로그램 생성 (Encoder + Decoder + Attention)
  
    - Seq2Seq (번역) 2015

    - 블로그1: https://hcnoh.github.io/2018-12-11-tacotron

  - nVidia 구현 (pytorch): https://github.com/NVIDIA/tacotron2

  - Tensorflow 구현체:

    - 깃헙 링크: https://github.com/TensorSpeech/TensorflowTTS

    - 예시: https://tensorspeech.github.io/TensorflowTTS/

- **Multi-Speaker (화자별), Style (스타일)**

  - 설명

    - Deep Voice 2 (바이두) 에서 제시함

      - 화자별 speaker embedding vector를 자동 생성하는 구조로 되어 있음

  - 예시:

    - 김태훈님 2017 네이버 데뷰 Deview

      - 발표 자료: https://deview.kr/2017/schedule/182

      - 실험 결과: https://carpedm20.github.io/tacotron/

    - 이봉준님 2018 네이버 데뷰 (이봉준: 현 네이버 클로바 팀)

      - 발표 자료: https://deview.kr/2018/schedule/247

    - 이영근님 2019 네이버 데뷰 (이영근: 네오사피엔스)

      - 발표 자료: https://deview.kr/2019/schedule/277