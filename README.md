# Atlas Vocálico | Vowel Atlas

**Fonética da Língua Inglesa II · UEPB · 2026.2**  
Prof. Dr. Leônidas Silva Jr. · v0.01_UEPB

O Atlas permite investigar a produção de doze vogais do inglês a partir de uma leitura gravada. O estudante mede os dois primeiros formantes (F1 e F2), constrói seu espaço vocálico e gera uma atividade em PDF.

## Para estudantes

Abra o endereço do GitHub Pages informado pelo professor. A interface inicia em inglês. Se preferir, clique em **PT** e abra o **Guia rápido**.

1. Grave as doze frases na ordem dos slides, com uma pausa breve entre elas. Salve tudo em um único WAV ou MP3. Se pular ou repetir uma frase, refaça a gravação.
2. Preencha **Aluno(a)** e **Matrícula**. Em **Medir vogais da gravação**, selecione o áudio. O roteiro já está incorporado.
3. Aguarde a análise. Clique em **OK** para baixar a planilha TXT. Abra-a em um editor de texto ou importe-a como UTF-8, usando tabulação como separador.
4. Confira as doze linhas. Em **Adicionar vogal**, insira a palavra, o símbolo IPA sem colchetes e os dois valores em Hz da mesma linha. Clique em **Ok** e repita para as demais vogais.
5. Confira o gráfico e a tabela. Use **Voltar uma vogal** para desfazer o último registro. Para corrigir uma linha anterior, exclua-a e registre-a novamente.
6. Clique em **Gerar atividade** e confira nome, matrícula, gráfico e tabela no PDF. **Baixar gráfico** gera um JPEG separado. Entregue a atividade pelo canal indicado pelo professor.

| Coluna do TXT | Conteúdo |
| --- | --- |
| PHRASE | Frase do roteiro |
| WORD | Palavra-alvo |
| IPA | Símbolo da vogal-alvo |
| F1_Hz | Primeiro formante, em hertz |
| F2_Hz | Segundo formante, em hertz |

Os símbolos IPA identificam os alvos do roteiro. As medidas representam a produção individual. No gráfico, F1 aumenta para baixo e F2 aumenta para a esquerda. Se uma célula estiver vazia ou a leitura estiver fora de ordem, consulte o professor antes de preencher a atividade.

## Funcionamento e privacidade

O áudio é processado no navegador. O Atlas carrega o Praat WebAssembly pela internet e pode carregar o Whisper para auxiliar o alinhamento. Use uma conexão ativa. Não é necessário instalar Python, Praat ou MFA.

Esta edição foi preparada para a leitura das doze frases da disciplina. A segmentação automática pode falhar, especialmente se houver ruído, pausas insuficientes ou mudanças de ordem. Para pesquisa, confira os intervalos e as estimativas antes da análise.

O navegador pode guardar localmente a identificação e as medidas registradas. Em computador compartilhado, baixe seus resultados e limpe os dados do site ao terminar. Não publique gravações, planilhas ou atividades identificadas no repositório.

========================
# Atualizações | Updates
========================

# Atlas Vocálico | Vowel Atlasv - 0.02_UEPB

**Fonética da Língua Inglesa II · UEPB · 2026.2**  
Prof. Dr. Leônidas Silva Jr. · v0.02_UEPB

Revisão de processamento acústico (07 de dezembro de 2026).

## Atividade
Abra o Atlas, escolha EN ou PT e preencha aluno(a) e matrícula. No modo de inglês americano, selecione um WAV ou MP3 com as doze leituras “I see WORD badly.” na sequência dos slides. Confirme o download da planilha. Transfira as medidas para o formulário, uma por vez. Baixe o gráfico ou use Gerar atividade. A folha A4 individual conserva o modelo original da v0.02_UEPB. Mantenha internet disponível para carregar as bibliotecas.

Os símbolos IPA identificam os alvos do protocolo. A realização pode divergir do alvo. O Atlas não força o posicionamento das vogais para coincidir com referências nativas.

## Método e revisão
A segmentação confronta a energia da fala com pistas acústicas de see. A transcrição automática é secundária. O motor é o Praat WebAssembly. Nas janelas internas com nove quadros a cada 5 ms, a mediana estável é adotada se ambos os formantes convergirem a até 5% do ponto médio ou se ambos os desvios-padrão locais forem de até 1% da mediana. O cálculo é revisto com deslocamentos de ±5 ms.

Nesta revisão, com largura de banda B2 entre 500 e 800 Hz e janela completa, são avaliados localmente tetos de 5250 a 6500 Hz em passos de 250 Hz, com cinco formantes. Retêm-se candidatas estáveis de B2 inferior a 500 Hz e com separação de F3 e F2 maior que B2. Um grupo de pelo menos três ajustes deve representar maioria das candidatas elegíveis. Seus centros ficam a até 20 ms entre si e os pares de frequências concordam a até 5% do maior valor de cada formante. Seleciona-se o par observado de menor soma de distâncias logarítmicas ao grupo. Sem consenso, a estimativa inicial é mantida e sinalizada. Para B2 acima de 800 Hz permanece a rotina adicional de tetos e ordens LPC alternativas. Não há valores manuais de referência no critério de seleção.

Em Revisar intervalos · TSV, consulte start_s, end_s e time_s em segundos. ceiling_consensus indica a seleção por consenso. support é o número de tetos concordantes. Os campos old_at_old, new_at_old, old_at_new e new_at_new são leituras pontuais para separar o efeito de configuração e tempo. As medidas finais estáveis são medianas e podem diferir das leituras pontuais. O intervalo original nunca é redefinido por esse teste de tetos.

Confira no Praat os avisos de ordem experimental (experimental_LPC), largura de banda alta (broad_B2), intervalo breve (short), sensibilidade a deslocamento (sensitive), discordância temporal (timing_disagreement) e pausa longa (gap). O programa não identifica o grau de proficiência. A revisão em duas gravações não constitui validação externa.

## Como citar

**APA 7**  
Silva Jr., L. (2026). *Vowel Atlas* (Version 0.02_UEPB) [Web application].

**ABNT**  
SILVA JR., Leônidas. **Atlas vocálico**. Versão 0.02_UEPB. [S. l.], 2026. Aplicativo web.

A seção **Como citar** no site publicado inclui o endereço de acesso.

© Leônidas Silva Jr., 2026. Conteúdo autoral sob [Creative Commons Atribuição 4.0 Internacional](https://creativecommons.org/licenses/by/4.0/). Componentes de terceiros permanecem sujeitos às respectivas licenças.
## GitHub Pages
O arquivo index.html contém a aplicação. Guarde a versão anterior antes de atualizar. Não publique os arquivos individuais dos participantes.
