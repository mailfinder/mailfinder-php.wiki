#Métodos

## ->setMaxTime(int)
** Recebe como parâmetro um inteiro equivalente em segundos
Método utilizado para definir qual o tempo máximo de uma requisição (em segundos).

*Quanto maior o tempo maior a assertividade*

Default: 30

Ex:
```php
$mailfinder->setMaxTime(30);
```

## ->validate(string)
** Recebe como parâmetro uma string equivalente ao email ao ser validado
Método utilizado para validar um email
##### Retorno (stdClass)
É retornado um objeto com os seguintes campos:

> **email:** Email validado

> **did_you_mean:** Indicação de emails próximos e possíveis

> **format_valid:** Devolve se o formato do email é válido

> **mx_found:** Se o servidor existe

> **smtp_check:** O servidor pode enviar emails

> **catch_all:** Domínio aceita qualquer usuário como existente

> **role:** Indica se o email é administrativo

> **disposable:** Email "throw away". Email temporário.

> **free:** Indica se o domínio é gratuito

> **score:** Score dado pelo Mailfinder para definir a "qualidade" desse email

> **cost:** Custo da validação

> **greylist:** O email foi considerado greylist

> **result:** Resultado da validação

> **runtime:** Tempo de execução para a validação

> **message:** Mensagem de resposta


Ex:
```php
$response = $mailfinder->validate('any@email.com');
```
