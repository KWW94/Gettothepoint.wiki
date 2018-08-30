# 주제 : Text Summarization
## 8월 16일 보고
  * vocab사이즈를 키워가며 실험 예정
    * vocab size 50000 => 100000 : 성능 변화 없음 
  * token의 길이가 긴 문장으로만 데이터셋을 구성하여 실험 => 긴문장에 얼마나 강인한지를 실험 예정
    * token수가 50개 이상만 실험  : 성능 변화 없음
## 8월 14일 보고
  * 지식인데이터
    * with word2vec, vocab size: 50000, 교집합단어의 df를 이용한 단어제거(filtering)
    * Pointer-generator는 충분한 epoch를 돌지 못한 결과인데 baseline보다 좋은 성능을 보이고 있다.
      * Pointer-generator를 만든 see도 학습중 생기는 nan문제가 있다고 이슈를 걸었다. 이 이슈는 저자도 해결을 하지 못했고 현재 나 또한 직면해있다.
      * 이러한 이슈로 인해 충분히 loss가 수렴하지 못하지만 성능은 잘나오고 있다.

|  <center>Model/Metric</center> |  <center>ROUGE SCORE-1</center> |  <center>ROUGE SCORE-2</center> |  <center>ROUGE SCORE-L</center> |
|:--------:|:--------:|:--------:|:--------:|
|**Pointer-generator**| *30.829744469639444*|*13.174350703210608* |*26.747047762634427* |
|**Pointer-generator + w2v + filtering** | *36.3402646098993*|*19.26208046838503* |*32.48225023295996* |  


  * TODO
    * vocab사이즈를 키워가며 실험 예정
    * token의 길이가 긴 문장으로만 데이터셋을 구성하여 실험 => 긴문장에 얼마나 강인한지를 실험 예정
    * baseline으로 textrank를 추가 할 것이며, 'token의 길이가 긴 문장으로만 데이터셋을 구성하여 실험'의 성능을 올리기위해 textrank로 불필요한 문장제거를 시도할 예정이다.
## 8월 9일 보고
  * 지식인데이터
    * w/o word2vec, vocab size: 50000  
    * Pointer-generator는 충분한 epoch를 돌지 못한 결과인데 baseline보다 좋은 성능을 보이고 있다.  

|  <center>Model/Metric</center> |  <center>ROUGE SCORE-1</center> |  <center>ROUGE SCORE-2</center> |  <center>ROUGE SCORE-L</center> |
|:--------:|:--------:|:--------:|:--------:|
|**Seq-to-Seq + attn( 구현 )** | *25.361636319325857*  |*5.97660726907284* |*22.206873958658893* |
|**Pointer-generator( 구현 )** | *30.829744469639444*|*13.174350703210608* |*26.747047762634427* |

## 8월 8일 보고
* 지식인데이터
  * baseline실험중
    * 실패케이스
*********************************************************************
target : 광주 에서 영광 [UNK] 해수욕장 을 가려는데 요
*********************************************************************
inference : 부산 [UNK] [UNK] [UNK] [UNK] [UNK] [UNK]
*********************************************************************
target : 자기 소개 좀 일본어 로 번역 좀 해 주세요 ㅜㅜ 부탁 ㅜㅜ
*********************************************************************
inference : [UNK] 에서 로 을 로 수 요 이 요 내공 요

    * 성공케이스

*********************************************************************
target : 저 에게 맞는 나이키 신발 추천 좀 요
*********************************************************************
inference : 키 155 맞는 나이키 신발 좀 주세요

    * 분석:
      * 문제: 타겟에 unk가 있을경우 inference에도 unk가 생기며 조사를 반복하거나 '내공'같은것을 생성한다.
      * 해결: 내공, 조사같은 것들을 타겟에서 제거를 해보고 단어장을 늘려볼예정.
## 8월 7일 보고
* 지식인 데이터
  * 필터링한 지식인 데이터셋 공유
    * 제목, 본문길이로 한번더 필터링 : 제목,본문길이가 3이하는 사용안함
    * Vocab만들기 : 50000, 80000, 100000, 120000, 150000 5가지의 vocab생성 - 총 단어수 : 대략 1000000 
    * Word2vec만들기... 시간이좀 걸림
  * 모델
    * baseline(seq to seq+ attn): 학습 가능하게 수정완료, w/o word2vec
    * Pointer-generator: 학습 가능하게 수정완료, w/o word2vec
    * 밤새 training시킬 예정

## 8월 3일 보고
* baseline만들기

|  <center>Model/Metric</center> |  <center>ROUGE SCORE-1</center> |  <center>ROUGE SCORE-2</center> |  <center>ROUGE SCORE-L</center> |
|:--------:|:--------:|:--------:|:--------:|
|**TEXTRANK-1sent( 구현 )** | *20.953039519077365*  |*6.676941023122997* |*14.560665652680393* |
|**Seq-to-Seq + attn( 구현 )** | *25.131604372843537*  |*9.916203812715029* |*22.23431737807469* |
|**Seq-to-Seq + attn( 구현 )** | *20.904642086059397*  |*5.079284959982887* |*17.573817976243934* |
|**Pointer-generator( 구현 )** | *33.33603872076951*|*19.767231046343596* |*30.702341439359838* |  
|**Pointer-generator( 구현 )** | *34.73292716056483*|*17.56587285100892* |*30.57834634271171* |  
## 8월 2일 보고
* 논문 구현: Get to the point- see et al.(2017)  
  * 논문 구현 검토를 위한 성능비교.(영어 데이터 셋)

|  <center>Model/Metric</center> |  <center>ROUGE SCORE-1</center> |  <center>ROUGE SCORE-2</center> |  <center>ROUGE SCORE-L</center> |
|:--------:|:--------:|:--------:|:--------:|
|**Seq-to-Seq + attn( Baseline )** | *30.49*  |*11.17* |*28.08* |
|**Pointer-generator( Get to the point model )** | *39.53* |*17.28* |*36.38* |
|**Seq-to-Seq + attn( 구현 )** | *25.131604372843537*  |*9.916203812715029* |*22.23431737807469* |
|**Seq-to-Seq + attn( 구현 )** | *20.904642086059397*  |*5.079284959982887* |*17.573817976243934* |
|**Pointer-generator( 구현 )** | *33.33603872076951*|*19.767231046343596* |*30.702341439359838* |  
|**Pointer-generator( 구현 )** | *34.73292716056483*|*17.56587285100892* |*30.57834634271171* |  
* 지식인데이터 셋
![ssss](https://media.oss.navercorp.com/user/10252/files/150f36a0-966b-11e8-9b3e-f48000b00767)
    * 필터링 완료
    * 선훈님께 보고후 데이터 기다리는 중
## 7월31일 보고
* 지식인 데이터셋 분석중
  * 기존의 jaccard를 이용한 분석의 문제점을 발견, 변형된 단어를 다른 취급함으로써 신뢰를 떨어트림
  * 그래서 단어의 원형을 복원해서 jaccard적용
  * 기존의 방식으로 짤리던 필요한 데이터들이 사용할수있는 범위의 스코어로 올라오게됨
* Get to the point논문 구현
  * baseline
    * seq2seq Loung 구현
    * seq2seq bahdadu 구현
  * Get to the point
    * 구현
  * 현재 baseline과 get to the point간의 성능 비교및 논문과 성능비교 중, 논문 성능보다 떨어지는데 이유는 전처리와 후처리(beam decoder)때문인걸로 보인다.

## 7월27일 보고
* 지식인 데이터 셋 분석중
  * 기존의 jaccard를 이용한 분석의 문제점을 발견, 변형된 단어를 다른 취급함으로써 신뢰를 떨어트림
  * 그래서 단어의 원형을 복원해서 jaccard적용
* Get to the point논문 구현을 위한 baseline구현중
  * Seq-attention-Seq 
    * 하이퍼 파라메터 튜닝중
    * 성능이 터무니 없이 안나옴...
## 7월26일 보고
* 지식인 데이터 셋 분석중
![default](https://media.oss.navercorp.com/user/10252/files/d811b8e2-9104-11e8-950c-6893b4475594)
* Get to the point논문 구현을 위한 baseline구현중
  * Seq-attention-Seq 
    * 하이퍼 파라메터 튜닝중
## 7월25일 보고
* Get to the point논문 구현을 위한 baseline구현중
* 지식인 데이터 셋 분석중
  * jaccard distance를 이용해서 분석중
  * 현재 0.5이하는 제목이 본문을 나타내지 못하는 걸로 분석됨
## 7월23일 보고
* Copy Network
  * 결과가 좋지않아서 수정중
  * the, [unk], ','이런것들을 카피하고 이런것들의 집중함.

* 지식인 데이터셋
  * 지식인 질문으로 질문의 제목으로 요약하는게 지식인 질문을 잘 요약하는 것인지 확인중
    * 현재 Jaccard distance를 이용하여 확인중

## 7월 20일 보고
* Copy Network 구현중
* 김선훈 멘토님에게 지식인 데이터셋의 일부를 받음
  * 필요한 테이블만 따로 저장

## 7월 19일 보고
* Seq2Seq + Loung attention

********************************************************************
ROUGE-1 recall : 21.747208037530445  
ROUGE-1 F1 : 14.735247486910408
********************************************************************
ROUGE-2 recall : 2.826018309889277  
ROUGE-2 F1 : 2.0510893369941567
********************************************************************
ROUGE-l recall : 20.20920690275513  
ROUGE-l F1 : 11.742692338164279
  * hyperparemeter를 튜닝하면 할수록 Rouge score가 올라가는걸 확인( 비슷한 데이터셋에서 Rouge-1 recall 26정도 기록 - 본 데이터셋은 사용안함.)
  * 약간의 hyperparemeter 튜닝 시도
* 지식인 데이터셋을 받을 예정
  * (source,summary)형태의 pair가 없음. 그래서 생각해봐야함
    * (내용, 제목)과 같은 형태로 진행할 예정이지만, 제목이 내용의 요약인지는.... 고민해봐야할듯.


## 7월 18일보고
* Seq2Seq + bahdanau attention
  * validation loss를 보고 중간에 끊어서 test set을 확인하면 성능이 썩 좋지 않음(BLEU : 0.1↓)
  * training set에 overfitting되기 쉬움
* Seq2Seq + Loung attention
  * 학습중
* 대표적인 Seq2Seq + attention을 적용해봤다. 이 이상의 결과를 도출하려면 최신논문의 기술들을 활용할 필요가 있다. 하지만 그 기술들이 지식인 데이터의 적합할지는 모르겠다.

## 7월 14일 보고
* Vanilla Seq2Seq에 attenton mechanism을 적용
    * bahdanau attention을 적용후 학습
    * 결과
![](https://media.oss.navercorp.com/user/10252/files/f0ec75b8-8926-11e8-9d95-680b0fb62983)
![](https://media.oss.navercorp.com/user/10252/files/f0dc262c-8926-11e8-9811-d136264b0d57)

    * 여전히 결과는 좋지 않습니다.
    * 특히나 입력과 상관없이 출력을 내는 현상은 아직도 나타나고 있습니다.
* 문제 해결을 위한 방법
  * 현재 데이터셋을 다시 전처리하여 학습중입니다.


## 7월 13일 보고
* Vanilla Seq2Seq를 이용한 Abstractive Summarization의 hyperparameter를 튜닝함으로써 성능을 높이고자 진행함
    * 하지만 별다른 성과는 없었음
    * 진행도중에 생긴 Vocabulary size가 커서 Vram을 많이 사용하는 문제를 해결하기 위해 Vocabulary생성시 min count를 10으로 늘리고 모든 단어를 소문자로 바꿈
* Vanilla Seq2Seq에 attenton mechanism을 적용
    * bahdanau attention을 적용후 학습중
    * Loung attention 적용 예정


## 7월 12일 보고
* Vanilla Seq2Seq를 이용한 Abstractive Summarization
  * Architecture
    * Encoder: 
      * layer : GRU(bi-directional) 
      * layer size : 1
      * hidden size : 256
    * Decoder: 
      * layer : GRU 
      * layer size : 1
      * hidden size : 256
* VALIDATION LOSS

![VALIDATION LOSS](https://media.oss.navercorp.com/user/10252/files/cf808812-8604-11e8-8424-2ded760888ed)

* RESULT

![RESULT](https://media.oss.navercorp.com/user/10252/files/0080073a-8605-11e8-9abd-9878a5cbd438)

* 결과를 보면 비슷한 요약을 반복하고 있다. 이것을 해결하기 위해 하이퍼 파라미터 튜닝을 진행하는 중

## 7월 11일 보고
* CNN/Daily mail dataset
  * Word Embedding
    * Word2vec학습완료
  * Vanilla Seq2Seq를 이용한 Abstractive Summarization학습중.
* KPI 설정중

## 7월 10일 보고
* CNN/Daily mail dataset구성 확인
  * 구성:
    * article, highlights로 구성됨
    * Multi Sentence Summarization
  * 전처리:
    * Text cleaning(특수기호 및 불용어처리)
    * Tokenizing
  * Word Embedding
    * Word2vec 학습

* GPU서버 받음
  * 필요한 package 설치
  * 전처리 및 원본데이터 GPU서버에 옮기는 방법 서치

## 7월 9일 보고
* KPI설정을 위한 주제 관련 논문 서치
  * Key Pharase Extraction
  * Abstractive Summarization
* 김선훈 멘토님과 주제 구체화
  * Text Summarization방식을 Abstractive Summarization으로 설정
  * Benchmark Dataset으로 CNN/Daily mail을 사용할 예정
    * CNN/Daily mail dataset의 구성을 확인예정
  * CNN/Daily mail dataset을 사용하게 된다면 간단한 모델을 이용한 Text Summarization 진행

## 7월 1주차 보고
* Connect 계정 발급
* CPU서버 접근 및 필요 Package 설치

