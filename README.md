# Documentação do Compilador CalcLang 2.0

## Estrutura da Tabela de Símbolos

A tabela de símbolos no nosso compilador CalcLang 2.0 é implementada como um dicionário Python (`symbol_table = {}`). Cada entrada no dicionário armazena o nome de uma variável como **chave** (string) e o seu valor numérico associado como **valor** (inteiro).

**Exemplo Prático:**
Após a execução da instrução CalcLang:

```calclang
SET varA 10

```

A tabela de símbolos conterá:

```python
{'varA': 10}

```

> **Nota:** Esta estrutura simples é perfeitamente adequada para a linguagem CalcLang, que em sua versão atual não suporta múltiplos escopos ou tipos de dados complexos para as variáveis.

---

## Estratégia de Detecção de Erros Semânticos

A detecção de erros semânticos ocorre durante a fase de análise semântica, enquanto o código-fonte CalcLang é lido linha por linha. Todos os erros semânticos são escritos para a saída padrão de erro (`sys.stderr`) junto com o número da linha correspondente, facilitando a depuração.

A estratégia inclui as seguintes verificações rigorosas:

* **Variável Não Declarada:** Antes de operações como `ADD`, `SUB`, `MUL`, `DIV` ou `PRINT` que utilizem uma variável, o compilador verifica se o nome existe na `symbol_table`. Se não for encontrada, o erro *Variável '[nome]' não declarada* é reportado.
* **Nome de Variável Inválido (`SET`):** No comando `SET`, verifica-se se o nome da variável é um identificador válido (utilizando o método `str.isidentifier()`) e se não conflita com as palavras reservadas da linguagem (`reserved_words`).
* **Valor Não Numérico (`SET`):** É garantido que o valor atribuído seja um número inteiro. Se a conversão para `int()` falhar, o compilador gera um erro.
* **Argumento Não Numérico ou Variável (Operações Aritméticas):** A função `resolve_operand` tenta converter o argumento para inteiro. Se a conversão falhar, ela verifica se é uma variável já declarada na `symbol_table`. Caso contrário, um erro é emitido (*argumento não numérico ou Variável '[nome]' não declarada*).
* **Número Incorreto de Argumentos:** Embora funcione como uma validação sintática prévia, o compilador garante que cada comando receba a quantidade exata de argumentos esperada (ex: `PRINT` espera 1 argumento; `SET` e operações aritméticas esperam 2). Violações geram relatórios de erro imediatos.

---

## Organização das Fases do Compilador

O compilador CalcLang 2.0 integra suas fases de forma sequencial, centralizadas dentro da função `translate_calclang`:

1. **Análise Léxica**
A linha atual é lida do arquivo de entrada e fatiada em *tokens* utilizando o método `line.split()`. O primeiro token detectado é imediatamente identificado como a operação a ser processada.
2. **Análise Sintática Simplificada**
É realizada uma verificação preliminar da quantidade de tokens lidos para determinar se a estrutura básica do comando é válida. Por exemplo, se uma operação aritmética ou um `SET` não contiver exatamente 3 partes, o compilador acusa um erro sintático estrutural.
3. **Análise Semântica (Fase Principal)**
Esta é a fase mais densa e ocorre para cada comando interpretado. Ela envolve:
* Verificação da operação contra as listas `reserved_words` e `valid_operations`.
* Validação das regras de nomeação de variáveis e de valores para atribuições (`SET`).
* Consulta à `symbol_table` via função central `resolve_operand` para checar declarações em comandos `PRINT` e operações matemáticas.
* Emissão de alertas para `sys.stderr` caso qualquer regra semântica seja quebrada.


4. **Geração de Código (Python)**
Se um comando CalcLang sobreviver às etapas léxica, sintática e semântica sem levantar erros, o código Python equivalente é gerado. Ele é então adicionado à lista de instruções `translated_code`. Apenas comandos estritamente válidos são traduzidos.

*Ao final de todo o processo, as instruções Python válidas acumuladas no `translated_code` são gravadas no arquivo de destino `output.py`.*

---

Você gostaria que eu adicionasse uma seção de "Pré-requisitos" ou de "Como Executar" com instruções de linha de comando para deixar este README ainda mais completo para os usuários do seu repositório?
