* O termo While traduzido para a língua portuguesa significa [Enquanto]
* A estrutura do C++ é a seguinte: int a=0,b=5;
* while(condição(//por exemplo(a<b){ //caso o código é verdade ele executa o que está dentro ate retornar falso(//por exemplo:(cout<<"Bom dia."<<endl;)}.
* Da maneira que o código está ele pintará (Bom dia.) até que você termine o programa.
* O problema foi que não definimos  um valor de a para alcançar b. Logo ele ficará em um loop . 
* Para corrigir o loop colocamos.
## Dentro do laço a=a+1 ou a++. 
* Assim o laço será repetido 5 vezes e retornará um valor booleano falso para o while. 
* Sairemos do laço while e o compilador irá executar o resto código.
##Aqui um código.
```#include <iostream>
#include<vector>
#include <list>
using namespace std;
vector<int> entrada()
{
  int rabbit,bird;
  cin>>rabbit>>bird;
  return {rabbit,bird};
}
int processamento(vector<int>& vec)
{
    int soma;
    soma=vec[0]+vec[1];
    return soma;
}
void saida(int soma)
{
    int bird=100;
    while (soma<=bird)
    {
        cout<<"Bom dia!"<<endl;
        soma=soma+10;
    }

}
int main ()
{
      vector<int> x = entrada();
      //aqui podemos colocar vector<int>x={5,5} ;
      int rabbit = processamento(x);
      saida(rabbit);
      return 0;
}
 ```

* entrada(5,5);
A saida será 10 "Bom dia."
