1: Testing Quality Of Predictions
> test vs tranining

2. error metric. 
an error metric quantifies how inaccurate our predictions were from the actual values
> MAE (mean absolute error) = ( | acutal(1) - pre(1) | + ... + | acutal(n) - pre(n) | ) / n

> MSE (mean squared error) = ( (acutal(1) - pre(1))^2 + ... + (acutal(n) - pre(n))^2 ) / n

4: Training Another Model
위에 나온 mse가 낮은지 높은지 모르기 때문에 다른걸 트래이닝 시켜 서로 값을 비교한다.

rmse = mse ** (1/2) 