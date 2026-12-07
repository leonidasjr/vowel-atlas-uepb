# Atlas Vocálico | Vowel Atlas

**Fonética da Língua Inglesa II · UEPB · 2026.2**  
Prof. Dr. Leônidas Silva Jr. · v0.02_UEPB

## [Abrir o Atlas Vocálico](https://leonidasjr.github.io/vowel-atlas-uepb/)

O Atlas permite investigar a produção de doze vogais do inglês a partir de uma leitura gravada. Nesta atividade, você vai medir as frequências dos dois primeiros formantes (F1 e F2), construir seu espaço vocálico e gerar uma atividade em PDF.

## Material de leitura | Reading materials

- [Abrir o material de leitura em PDF | Open the reading task](https://leonidasjr.github.io/vowel-atlas-uepb/Vowel_Atlas_Reading_Task.pdf)
- [Baixar os slides em PowerPoint | Download the slides](https://leonidasjr.github.io/vowel-atlas-uepb/Vowel_Atlas_Reading_Task.pptx)

Os dois arquivos contêm as mesmas 12 frases, na ordem usada pelo Atlas. O primeiro slide traz as instruções. Comece a gravar antes da frase 01 e leia em voz alta apenas as frases em inglês. Encerre a gravação após a frase 12.

No Atlas, os botões **Material de leitura** (PDF) e **Baixar slides** (PPTX) ficam junto ao **Guia rápido** e também no primeiro passo do guia.

## Para estudantes

O Atlas abre em inglês. Se preferir acompanhar as instruções em português, clique em **PT** e abra o **Guia rápido**. Mantenha a conexão com a internet durante a análise.

1. **Grave as doze frases.** Escolha um ambiente silencioso e leia as frases na ordem dos slides, no seu ritmo habitual, com uma pausa breve entre elas. Salve toda a leitura em um único arquivo **WAV ou MP3**. Se pular ou repetir uma frase, refaça a gravação completa.
2. **Selecione o áudio.** Preencha **Aluno(a)** e **Matrícula**. Em **Medir vogais da gravação**, escolha o arquivo. O roteiro já está incorporado ao Atlas.
3. **Baixe a planilha.** Aguarde o fim da análise e clique em **OK** para salvar o TXT. Abra-o em um editor de texto ou importe-o em um programa de planilhas. Selecione a codificação **UTF-8** e use **tabulação** como separador.
4. **Registre uma vogal por vez.** Confira se há doze linhas de dados. Em **Adicionar vogal**, insira a palavra, o símbolo IPA sem colchetes e os valores de F1 e F2 da mesma linha. Clique em **Ok**. Repita até o contador indicar **12 de 12 vogais**.
5. **Revise o gráfico e a tabela.** Use **Voltar uma vogal** para desfazer o último registro. Para corrigir uma linha anterior, exclua a medida na tabela e registre-a novamente.
6. **Gere e entregue a atividade.** Clique em **Gerar atividade**. Abra o PDF e confira seu nome, sua matrícula, o gráfico e a tabela com as doze medidas. **Baixar gráfico** salva uma imagem JPEG separada. Entregue o PDF pelo canal indicado pelo professor.

### Como passar os dados do TXT para o Atlas

| Coluna do TXT | Conteúdo | O que fazer no Atlas |
| --- | --- | --- |
| `PHRASE` | Frase do roteiro | Confira a ordem da leitura. |
| `WORD` | Palavra-alvo | Em “I see beat badly.”, digite apenas *beat*. |
| `IPA` | Símbolo da vogal-alvo | Selecione o símbolo no teclado do Atlas ou digite-o sem colchetes. |
| `F1_Hz` | Primeiro formante, em hertz | Copie o valor para **F1 (Hz)**. |
| `F2_Hz` | Segundo formante, em hertz | Copie o valor para **F2 (Hz)**. |

**Use as medidas da sua gravação.** Os símbolos IPA identificam os alvos do roteiro. Os valores de F1 e F2 descrevem a sua produção e podem diferir dos que aparecem em **Mostrar exemplo**. No gráfico, F1 aumenta de cima para baixo e F2 aumenta da direita para a esquerda.

### Dúvidas frequentes

- **Meu celular gravou em M4A.** Exporte ou converta o áudio para WAV ou MP3. Trocar apenas a extensão do arquivo não faz a conversão.
- **Uma célula ficou vazia ou a leitura está fora de ordem.** Guarde o áudio e o TXT e consulte o professor antes de preencher a atividade. Deixe a medida em branco até receber orientação.
- **Baixei apenas uma imagem.** Volte ao Atlas e clique em **Gerar atividade** para obter o PDF completo.

## Funcionamento e privacidade

O áudio é processado no navegador. O Atlas carrega o Praat WebAssembly pela internet e pode carregar o Whisper para auxiliar o alinhamento. Use uma conexão ativa. Não é necessário instalar Python, Praat ou MFA.

Esta edição foi preparada para a leitura das doze frases da disciplina. A segmentação automática pode falhar, especialmente quando há ruído, pausas insuficientes ou mudanças na ordem das frases. Para fins de pesquisa, confira os intervalos e as estimativas antes de analisar os dados.

O navegador pode guardar localmente a identificação e as medidas registradas. Em computador compartilhado, baixe seus resultados em um local pessoal e limpe os dados do site ao terminar. Não publique gravações, planilhas ou atividades identificadas no repositório.

---

## Atualizações | Updates

### Atlas Vocálico | Vowel Atlas · v0.02_UEPB

**Fonética da Língua Inglesa II · UEPB · 2026.2**  
Prof. Dr. Leônidas Silva Jr. · v0.02_UEPB

**7 de dezembro de 2026 · Revisão do processamento acústico e acesso aos slides**

### Atividade

Abra o Atlas, escolha **EN** ou **PT** e preencha **Aluno(a)** e **Matrícula**. No modo **Inglês americano**, selecione um WAV ou MP3 com as doze leituras de “I see WORD badly.” na sequência dos slides. Em cada frase, `WORD` corresponde à palavra-alvo.

Confirme o download da planilha e transfira as medidas para o formulário, uma por vez. Use **Baixar gráfico** para salvar o JPEG ou **Gerar atividade** para obter o PDF. A folha A4 individual conserva o modelo original da v0.02_UEPB. Mantenha a conexão com a internet para carregar as bibliotecas.

Os símbolos IPA identificam os alvos do protocolo. A realização pode divergir do alvo. O Atlas preserva as medidas individuais, mesmo quando duas vogais-alvo ocupam posições próximas no gráfico ou se afastam das referências de falantes nativos.

### Método e revisão

#### Segmentação e escolha do instante de medição

O Atlas compara a energia do sinal de fala com pistas acústicas da palavra *see* para localizar o núcleo vocálico da palavra-alvo. A transcrição automática tem função auxiliar. O Praat WebAssembly estima os formantes.

Dentro do intervalo vocálico, o Atlas compara o ponto médio com a janela mais estável de nove quadros consecutivos, espaçados em 5 ms. Usa as medianas de F1 e F2 dessa janela quando pelo menos uma das seguintes condições é atendida.

- **Convergência.** Para cada formante, a mediana difere em até 5% do respectivo valor no ponto médio.
- **Baixa dispersão local.** Para cada formante, o desvio-padrão local corresponde a até 1% da respectiva mediana.

Se nenhuma condição for atendida, o Atlas usa o par do ponto médio. Para verificar a sensibilidade temporal, repete o cálculo deslocando o intervalo em −5 ms e +5 ms.

#### Revisão do teto de análise formântica

Quando a largura de banda do segundo formante (B2) está entre 500 e 800 Hz e há uma janela completa, o Atlas reavalia o trecho com cinco formantes e tetos de 5.250 a 6.500 Hz, em passos de 250 Hz.

1. **Seleção das estimativas.** O Atlas retém as estimativas estáveis com B2 inferior a 500 Hz e separação entre F3 e F2 maior que B2.
2. **Verificação do consenso.** Pelo menos três configurações devem formar um grupo que represente a maioria das estimativas elegíveis. Os centros das janelas devem distar até 20 ms entre si. Para cada formante, a diferença entre duas estimativas do grupo deve ser de até 5% do maior dos dois valores.
3. **Escolha do par.** Entre os pares observados, o Atlas seleciona aquele com a menor soma das distâncias logarítmicas aos demais pares do grupo. Sem consenso, mantém a estimativa inicial e sinaliza a ocorrência para revisão.

Quando B2 supera 800 Hz, permanece a rotina adicional de avaliação de tetos e ordens alternativas de predição linear (LPC). O algoritmo não utiliza valores de referência medidos manualmente para selecionar o par. A revisão dos tetos preserva os limites originais da vogal.

#### Como consultar a auditoria

Em **Revisar intervalos · TSV**, consulte os campos abaixo. O instante de medição pode mudar dentro do mesmo intervalo vocálico.

| Campo | Interpretação |
| --- | --- |
| `start_s` e `end_s` | Início e fim do intervalo vocálico, em segundos. |
| `time_s` | Instante selecionado ou centro da janela estável, em segundos. |
| `ceiling_consensus` | Aviso na coluna `flags` de que a seleção resultou do consenso entre tetos. |
| `support` | Número de tetos concordantes. |
| `old_at_old_F1` e `old_at_old_F2` | Configuração inicial no instante inicial. |
| `new_at_old_F1` e `new_at_old_F2` | Configuração revisada no instante inicial. |
| `old_at_new_F1` e `old_at_new_F2` | Configuração inicial no instante revisado. |
| `new_at_new_F1` e `new_at_new_F2` | Configuração revisada no instante revisado. |

As quatro combinações permitem separar o efeito da configuração do efeito do instante de medição. São leituras pontuais e podem diferir das medidas finais obtidas pelas medianas da janela estável.

#### Ocorrências que merecem conferência no Praat

| Aviso em `flags` | O que conferir |
| --- | --- |
| `experimental_LPC` | Uso de uma ordem experimental de predição linear. |
| `broad_B2` | Largura de banda elevada de F2. |
| `short` | Intervalo breve, sem janela completa para avaliar a estabilidade. |
| `sensitive` | Sensibilidade das medidas ao deslocamento temporal. |
| `timing_disagreement` | Discordância entre os instantes sugeridos pelos métodos de segmentação. |
| `gap` | Pausa longa antes da palavra-alvo. |

O programa não identifica o grau de proficiência. A revisão em duas gravações não constitui validação externa.

## Como citar

**APA 7**  
Silva Jr., L. (2026). *Vowel Atlas* (Version 0.02_UEPB) [Web application]. <https://leonidasjr.github.io/vowel-atlas-uepb/>

**ABNT**  
SILVA JR., Leônidas. **Atlas vocálico**. Versão 0.02_UEPB. [S. l.], 2026. Aplicativo web. Disponível em: <https://leonidasjr.github.io/vowel-atlas-uepb/>. Acesso em: 7 dez. 2026.

A seção **Como citar** no site publicado também inclui o endereço de acesso.

---

© Leônidas Silva Jr., 2026. Conteúdo autoral sob [Creative Commons Atribuição 4.0 Internacional](https://creativecommons.org/licenses/by/4.0/). Componentes de terceiros permanecem sujeitos às respectivas licenças.
