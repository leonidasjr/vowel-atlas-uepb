# Vowel Atlas | Atlas Vocálico 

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

## Como publicar no GitHub Pages

1. Crie um repositório público, por exemplo `atlas-vocalico-uepb`. Deixe desmarcada a criação automática do README.
2. Extraia o ZIP. Na página inicial do repositório vazio, clique em **uploading an existing file**. Se o repositório já contiver arquivos, use **Add file → Upload files**.
3. Arraste `index.html` e `README.md` diretamente para a raiz. Clique em **Commit changes** e confirme na branch `main`.
4. Em **Settings → Pages → Build and deployment**, escolha **Deploy from a branch** em **Source**.
5. Selecione **main** e **/(root)**. Clique em **Save**.
6. Aguarde a publicação e abra **Settings → Pages → Visit site**. O endereço habitual é `https://SEU-USUARIO.github.io/atlas-vocalico-uepb/`. Copie o endereço efetivamente exibido pelo GitHub.
7. Antes de distribuir o link, teste em uma janela privada. Confira o Guia rápido, o download do TXT e a geração do PDF.

Para atualizar, substitua o `index.html` na mesma branch e confirme o commit. Se a página não abrir, confira se o arquivo está na raiz e consulte **Actions** para verificar a publicação.

[Criação do site](https://docs.github.com/pt/pages/getting-started-with-github-pages/creating-a-github-pages-site) · [Configuração da publicação](https://docs.github.com/pt/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Como citar

**APA 7**  
Silva Jr., L. (2026). *Vowel Atlas* (Version 0.01_UEPB) [Web application].

**ABNT**  
SILVA JR., Leônidas. **Atlas vocálico**. Versão 0.01_UEPB. [S. l.], 2026. Aplicativo web.

A seção **Como citar** no site publicado inclui o endereço de acesso.

© Leônidas Silva Jr., 2026. Conteúdo autoral sob [Creative Commons Atribuição 4.0 Internacional](https://creativecommons.org/licenses/by/4.0/). Componentes de terceiros permanecem sujeitos às respectivas licenças.
