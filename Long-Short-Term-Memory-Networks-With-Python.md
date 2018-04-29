## RNN의 원리

계층의 출력이 순환하는 인공신경망. Hidden Layer의 결과가 다음계층으로 넘어갈 뿐만 아니라, **자기 계층**으로 다시 들어옴.
 * 신호를 순환하여 시계열(Time-series) 신호와 같이 상호 관계가 있는 신호를 처리하는 인공신경망
 * 출력된 신호가 계속 순환하여 활성화함수를 반복적으로 거치게 되면 경사값을 구하기 힘들어질수 있음. 
   (일부, 활성화함수는 신호가 커지면 특정값으로 수렴하여 미분값이 작아지는 경향이 있음.)
 * 이를 방지하기 위해서는 곱셉보다는 덧셈등을 이용하여 과거의 값을 처리하는 것이 유리함.

## LSTM

입력 조절 벡터, 망각 벡터, 출력 조절 벡터를 이용하여 입력과 출력신호를 게이팅(Gating)함. 
**게이팅**은 신호의 양을 조정해주는 기법임. 
 * 입력 조절벡터: 입력신호가 tanh 활성화 함수의 fully connected layer를 거친 이후의 값을 조절
 * 망각벡터: 과거 입력의 일부르 현재 입력에 반영
 * 출력조절벡터: 과거의 값과 수정된 입력값을 고려해 tanh 활성화 함수로 게이팅을 수행
**게이팅된 최종 결과**가 출력 조절벡터로 나가게 됨.

## LSTM with Python 예제 (Air Pollution)

https://machinelearningmastery.com/multivariate-time-series-forecasting-lstms-keras/

https://machinelearningmastery.com/lstms-with-python/

$37 USD

The Long Short-Term Memory network, or LSTM for short, is a type of recurrent neural network that achieves state-of-the-art results on challenging prediction problems.

In this laser-focused Ebook written in the friendly Machine Learning Mastery style that you’re used to, finally cut through the math, research papers and patchwork descriptions about LSTMs.

Using clear explanations, standard Python libraries and step-by-step tutorial lessons you will discover what LSTMs are, and how to develop a suite of LSTM models to get the most out of the method on your sequence prediction problems.

About the Ebook:

PDF format Ebook.
3 parts, 14 step-by-step tutorial lessons, 246 pages.
6 LSTM model architectures.
45 Python (.py) files.