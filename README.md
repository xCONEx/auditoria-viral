# auditoria-viral

Skill para o Claude Code que audita suas últimas 10 postagens (X, Instagram Reels, TikTok, Shorts)
contra 10 mecanismos de distribuição de algoritmo.

Ela entrega:

1. o sinal que você está deixando passar fome (salvos, respostas, compartilhamentos);
2. o hábito que pode estar ativando pesos negativos (silenciar, ocultar);
3. seus 3 piores ganchos reescritos para a primeira hora.

## Instalar

Mac ou Linux, no Terminal:

```bash
git clone https://github.com/xCONEx/auditoria-viral.git ~/.claude/skills/auditoria-viral
```

Windows, no PowerShell:

```powershell
git clone https://github.com/xCONEx/auditoria-viral.git "$HOME\.claude\skills\auditoria-viral"
```

Sem git: clique em **Code > Download ZIP**, extraia e coloque a pasta com o nome
`auditoria-viral` dentro de `.claude/skills`.

Depois abra uma sessão nova do Claude Code.

## Usar

Digite `/auditoria-viral` e mande, para cada uma das 10 postagens:

- o texto ou um print da capa, com o começo completo;
- a rede e a data;
- visualizações, curtidas, comentários, salvos e compartilhamentos.

Exemplo:

```
/auditoria-viral
Post 1 (X, 20/12): "texto do post"
12.000 views, 180 curtidas, 14 respostas, 90 salvos, 6 reposts
...
```

Também serve para checar um post antes de publicar: cole o rascunho e peça a revisão.

## Atualizar

```bash
git -C ~/.claude/skills/auditoria-viral pull
```

## Limites

- Os pesos e números são afirmações do autor do material de origem, não dados confirmados pelas plataformas.
- Silenciar e ocultar não aparecem nas métricas, então essa parte é inferência.
- Nada aqui garante que um post vai viralizar. A skill não publica nada.

## Crédito

Baseada no carrossel "How Algorithms Decide What Goes Viral", de
[@vladsvitanko](https://x.com/vladsvitanko/status/2137172933818876190), resumido com palavras próprias.
