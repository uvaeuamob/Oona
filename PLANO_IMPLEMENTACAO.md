# Oona: plano de implementação

App de manifestação (lei da suposição), pt-BR, para Android, hospedado pela usuária (ex.: GitHub Pages).

## Decisões
- Nome Oona, ícone de lua nova, sem mascote e sem gratidão.
- Céu noturno: azul escuro e amarelo claro. O modo claro usa azul; o escuro (do celular), azul meia-noite.
- Visual fofo e decorado, interface simples.
- 4 abas: Hoje, Áudios, Diário, Lista (com Métodos novos).
- Abre nas manifestações de hoje.
- Prioridades: subliminais, afirmações, métodos e backup.

## Arquivos
index.html (app, JS puro), manifest.webmanifest, sw.js (rede primeiro, cache de reserva), ícones.

## Dados
- localStorage `oona-v1`: `{manifs:[{id,text,method:'robo'|'supo',meta}], logs:{'AAAA-MM-DD':{c:{id:n},g}}, media:[{id,title,type:'link'|'file',url,kind}], diary:[{id,t,text}], sub:{dur,vis,vol,flash,extra,music,off}, dd}`
- IndexedDB `oona-media`, store `f`: arquivos enviados (fora do backup).
- robo conclui com contagem >= meta; supo com 1. Sequência: dias 100% (hoje aberto conta a partir de ontem).

## Manutenção
- `render()` redesenha a aba; cliques por `data-a`; escapar texto com `esc()`.
- O player `#pl` fica fora do `render()` para continuar tocando.
- Métodos: lista `METHODS` [nome, explicação, repetições; 0 = vai para o Diário].
- Sem alert/confirm; excluir pede segundo toque.
- Ao mudar arquivos em cache, subir a versão `C` no sw.js.

## Pendente
Fotos e mural (vision board), visão semanal, lembretes, playlists, timer para desligar.
