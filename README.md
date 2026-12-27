# Pesquisa e direção de design

A skill `$pesquisa-design` pesquisa referências a cada briefing, descobre e combina skills especializadas conforme cada tarefa, apresenta um plano na conversa e desenvolve o site em uma pasta própria. A publicação do site exige um pedido explícito.

## Instalar no Codex local pelo PowerShell

Com Git autenticado na conta que tem acesso a este repositório privado, execute uma vez para disponibilizar a skill nos seus projetos.

```powershell
git clone https://github.com/yRicke/pesquisa-design.git "$HOME/.agents/skills/pesquisa-design"
```

Abra uma nova sessão do Codex. Para atualizar uma instalação feita por esse comando, use `git -C "$HOME/.agents/skills/pesquisa-design" pull --ff-only`.

## Criar um site

> $pesquisa-design Crie um site novo para uma marca de luminárias artesanais. Quero que o visitante gire a peça em 3D, ajuste a luz e solicite um orçamento. Priorize celulares intermediários.

O plano relaciona cada referência a uma decisão visual e identifica as skills selecionadas, como GSAP, LottieFiles Motion Design ou img2threejs, com fonte, finalidade, justificativa e disponibilidade. A seleção é dinâmica, incluindo novas skills conforme o projeto. Instalações e integrações respeitam as permissões do ambiente. A implementação inclui movimento, alternativa leve para o 3D e verificação de navegação e desempenho. A pesquisa depende de acesso à web. Inspeção visual e medições dependem das ferramentas disponíveis na sessão.

## Parar no plano

> $pesquisa-design Faça apenas a pesquisa e o plano para um festival de jazz. Explore cartazes impressos e transições inspiradas no ritmo dos shows. A agenda precisa funcionar bem no celular.
