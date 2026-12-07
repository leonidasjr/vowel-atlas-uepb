# Vowel Atlas • v0.02_UEPB
Revisão acústica de dezembro de 2026. Fonética da Língua Inglesa II • UEPB • Leônidas Silva Jr.

## Atividade
Abra o Atlas, escolha EN ou PT e preencha aluno(a) e matrícula. No modo de inglês americano, selecione um WAV ou MP3 com as doze leituras “I see WORD badly.” na sequência dos slides. Confirme o download da planilha. Transfira as medidas para o formulário, uma por vez. Baixe o gráfico ou use Gerar atividade. A folha A4 individual conserva o modelo original da v0.02_UEPB. Mantenha internet disponível para carregar as bibliotecas.

Os símbolos IPA identificam os alvos do protocolo. A realização pode divergir do alvo. O Atlas não força o posicionamento das vogais para coincidir com referências nativas.

## Método e revisão
A segmentação confronta a energia da fala com pistas acústicas de see. A transcrição automática é secundária. O motor é o Praat WebAssembly. Nas janelas internas com nove quadros a cada 5 ms, a mediana estável é adotada se ambos os formantes convergirem a até 5% do ponto médio ou se ambos os desvios-padrão locais forem de até 1% da mediana. O cálculo é revisto com deslocamentos de ±5 ms.

Nesta revisão, com largura de banda B2 entre 500 e 800 Hz e janela completa, são avaliados localmente tetos de 5250 a 6500 Hz em passos de 250 Hz, com cinco formantes. Retêm-se candidatas estáveis de B2 inferior a 500 Hz e com separação de F3 e F2 maior que B2. Um grupo de pelo menos três ajustes deve representar maioria das candidatas elegíveis. Seus centros ficam a até 20 ms entre si e os pares de frequências concordam a até 5% do maior valor de cada formante. Seleciona-se o par observado de menor soma de distâncias logarítmicas ao grupo. Sem consenso, a estimativa inicial é mantida e sinalizada. Para B2 acima de 800 Hz permanece a rotina adicional de tetos e ordens LPC alternativas. Não há valores manuais de referência no critério de seleção.

Em Revisar intervalos · TSV, consulte start_s, end_s e time_s em segundos. ceiling_consensus indica a seleção por consenso. support é o número de tetos concordantes. Os campos old_at_old, new_at_old, old_at_new e new_at_new são leituras pontuais para separar o efeito de configuração e tempo. As medidas finais estáveis são medianas e podem diferir das leituras pontuais. O intervalo original nunca é redefinido por esse teste de tetos.

Confira no Praat os avisos de ordem experimental (experimental_LPC), largura de banda alta (broad_B2), intervalo breve (short), sensibilidade a deslocamento (sensitive), discordância temporal (timing_disagreement) e pausa longa (gap). O programa não identifica o grau de proficiência. A revisão em duas gravações não constitui validação externa.

## GitHub Pages
O arquivo index.html contém a aplicação. Guarde a versão anterior antes de atualizar. Não publique os arquivos individuais dos participantes.
