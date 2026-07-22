# sessao-02

Nesta sessão foram realizadas análises dos logs de autenticação SSH do sistema Linux, com o objetivo de identificar:

- Tentativas de login falhadas.
- Possíveis origens de ataques de força bruta.
- Acessos SSH realizados com sucesso.

O ficheiro analisado foi:

```bash
/var/log/auth.log
1. Acesso ao diretório de logs
Comando executado
cd /var/log/
Objetivo

Aceder ao diretório onde são armazenados os principais ficheiros de registo do sistema.

2. Pesquisa de tentativas de login falhadas
Comando executado
grep "Failed password" auth.log
Resultado
Sem resultados encontrados.
Análise

Não foram encontradas tentativas de autenticação SSH falhadas no período analisado.

3. Identificação dos IPs com falhas de autenticação
Comando executado
grep "Failed password" auth.log | awk '{print $11}' | sort | uniq -c | sort -nr
Resultado
Sem resultados encontrados.
Análise

O comando foi utilizado para:

Extrair os endereços IP associados às falhas de login.
Contabilizar a quantidade de tentativas por IP.
Ordenar os resultados do maior para o menor número de ocorrências.

Como não existiam entradas de Failed password, nenhum IP suspeito foi identificado.

4. Erro de comando
Comando executado inicialmente
sort -
nr
Resultado
Command 'nr' not found, but can be installed with:

apt install netrw
Análise

O erro ocorreu porque a opção do comando sort foi separada incorretamente.

O correto é:

sort -nr

Onde:

-n → ordenação numérica.
-r → ordem inversa (maior para menor).
5. Pesquisa de acessos SSH bem-sucedidos
Comando executado
grep -E "Accepted password|Accepted publickey" auth.log
Resultado
Sem resultados encontrados.
Análise

Não foram encontrados registos de autenticações SSH realizadas com sucesso utilizando:

Palavra-passe (Accepted password)
Chave pública (Accepted publickey)
6. Conclusão

A análise do ficheiro auth.log permitiu verificar o histórico de autenticações SSH do servidor.

Resultados obtidos:

✅ Nenhuma tentativa de login falhada encontrada.
✅ Nenhum endereço IP associado a ataques de força bruta identificado.
✅ Nenhum acesso SSH autorizado registado no período analisado.
✅ Logs de autenticação verificados corretamente.
Estado Final

O servidor não apresentou sinais de tentativas de acesso SSH suspeitas durante a análise realizada.
