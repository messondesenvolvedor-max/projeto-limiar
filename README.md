# Protocolo Limiar

Protocolo gamificado de 90 dias para resetar hábitos de estímulo e reconstruir o desempenho cognitivo. Tem quatro testes de laboratório (Reflexo, Sequência, Stroop e N-back), missões diárias com XP e sequência, e o modo Tudo ou nada.

É um site estático: não tem servidor, build nem dependências.

## Arquivos

- `index.html`: o site inteiro (HTML, CSS e JavaScript juntos). É o único arquivo indispensável.
- `favicon.svg`: o ícone da aba do navegador.
- `README.md`: este guia.

## Publicar no GitHub Pages (grátis)

1. No GitHub, crie um repositório **público** (por exemplo, `limiar`).
2. Envie os arquivos para a raiz do repositório: **Add file > Upload files**, arraste `index.html`, `favicon.svg` e `README.md` e clique em **Commit changes**. O `index.html` precisa ficar na raiz, fora de qualquer pasta.
3. Vá em **Settings > Pages**. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e clique em **Save**.
4. Espere cerca de um minuto. O endereço fica `https://SEU-USUARIO.github.io/limiar/`.

## Como os dados são guardados

Tudo fica no navegador de quem usa, neste endereço (`localStorage`). Não existe conta nem sincronização.

- O progresso não passa de um aparelho ou navegador para outro.
- Limpar os dados do navegador apaga o progresso.
- Para guardar uma cópia, abra **Ajustes > Copiar meus dados**.

## Testar no computador

Abra o `index.html` direto no navegador, ou, na pasta dos arquivos, rode `python3 -m http.server` e acesse `http://localhost:8000`.

## Observações

- A fonte (DM Sans) vem do Google Fonts. Sem internet, o site usa uma fonte do sistema e continua funcionando.
- O Limiar não trata nenhuma condição de saúde. Insônia, TDAH, depressão ou ansiedade persistentes pedem avaliação profissional.
