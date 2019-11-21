# Como usar o sonar

Para se utilizar os sonares com a biblioteca é necessário utilizar as funções:

`float lerSensorSonarLateral()`

`float lerSensorSonarFrontal()`

As funções acima é usada para determinar qual a distância entre um obstáculo e os sensores. Cada vez que a função é chamada ela retorna um valor equivalente a distância. Como podemos ver, o valor retornado pela função é do tipo float. Se um objeto estiver a distância de 30 cm o valor retornado é 30. O valor retornado por essa função é dado em cm.