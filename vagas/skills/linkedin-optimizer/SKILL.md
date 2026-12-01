---
name: linkedin-optimizer
description: Otimiza LinkedIn e posicionamento profissional com base nas transcrições do módulo LinkedIn (Luciana RH Sincero) e nas vagas-alvo do usuário. Use quando o usuário pedir para revisar/reescrever perfil do LinkedIn, headline, sobre, experiências, palavras-chave, nomenclatura de cargos, ou pedir estratégia para "vencer o LinkedIn" para determinadas vagas.
---

# linkedin-optimizer

Skill para transformar o perfil do usuário + vagas-alvo em um LinkedIn otimizado para busca de recrutadores e aderência a vagas.

## Quando usar

- Usuário cola perfil do LinkedIn (texto, PDF exportado, seções copiadas) e/ou descreve experiências.
- Usuário cola links/descrições de vagas-alvo.
- Usuário pede: "otimize meu LinkedIn", "ajuste headline/sobre/experiências", "adeque meu perfil para essas vagas", "vença o ATS/algoritmo do LinkedIn" (tratar como otimização de busca/aderência, sem promessas irreais).

## Fontes de verdade

1. **Transcrições do curso**: `references/principios-linkedin.md` (resumo consolidado). Se precisar de detalhe, leia os `.txt` em:
   - `~/Downloads/Hotmart/luciana-rh-sincero/1_linkedin/1.atualizacao-linkedin/1.atualizacao-linkedin.txt`
   - `~/Downloads/Hotmart/luciana-rh-sincero/1_linkedin/2.aula-1-linkedin-entenda-o-objetivo-do-linkedin-e-como-voce-deve-utiliza-lo/2.aula-1-linkedin-entenda-o-objetivo-do-linkedin-e-como-voce-deve-utiliza-lo.txt`
   - `~/Downloads/Hotmart/luciana-rh-sincero/1_linkedin/3.aula-2-funcionalidades-principais-do-linkedin/3.aula-2-funcionalidades-principais-do-linkedin.txt`
   - `~/Downloads/Hotmart/luciana-rh-sincero/1_linkedin/4.aula-3-descritivos-e-nomenclaturas-de-cargos/4.aula-3-descritivos-e-nomenclaturas-de-cargos.txt`
2. **Perfil atual do usuário**: o que ele fornecer.
3. **Vagas-alvo**: descrições fornecidas pelo usuário; se ele der só links, usar `webfetch` quando útil para extrair requisitos.

## Fluxo de trabalho

### 1) Intake (pedir só o que falta)

Confirme/peça:
- Perfil atual: headline, sobre, experiências (cargo, empresa, datas, bullets), formação, idiomas, skills, localização/pretensão.
- 3-5 vagas-alvo (texto ou links) ou cargo-alvo + senioridade + segmento.
- Restrições: quer mudar de área? aceita cargo abaixo? remoto/híbrido/presencial? idioma real?
- Evidências: resultados, métricas, projetos, ferramentas, certificações que consegue defender.

Não invente experiência. Marque lacunas como `[CONFIRMAR: ...]`.

### 2) Extrair palavras-chave das vagas

- Leia 3-5 vagas-alvo. Monte tabela mental/lista: cargo(s), responsabilidades, requisitos obrigatórios, desejáveis, ferramentas, metodologias, segmento, idioma.
- Separe **must-have** (aparece repetido/obrigatório) vs **nice-to-have**.
- Cruze com experiência real do usuário. Só incluir keyword se defensável.
- Identifique nomenclaturas de cargo de mercado (PT/EN/sigla) equivalentes às atividades do usuário.

### 3) Diagnóstico do perfil atual

Avalie contra princípios:
- Headline: é isca? tem cargo-alvo + variações PT/EN + stack/certificação? <= 5 termos principais? evita bagunça?
- Sobre: vitrine ou genérico? tem identidade, formação/idioma, expertise, empresas, skills? fácil de escanear?
- Experiências: nomenclatura de mercado? descritivos ricos? ferramentas/como fazia/resultados? palavras-chave das vagas?
- Idiomas: campo preenchido corretamente?
- Gaps: requisitos das vagas não cobertos; keywords presentes mas sem evidência.

### 4) Entregar otimização

Produza saída estruturada em Markdown:

```markdown
## Diagnóstico rápido
- Pontos fortes: ...
- Gaps críticos para as vagas-alvo: ...
- Nomenclatura de cargo recomendada: ... (justificativa por similaridade de atividades)

## Mapa de palavras-chave (vagas x perfil)
| Keyword/requisito | Tipo | Presente no perfil? | Onde inserir | Evidência do usuário / CONFIRMAR |

## Headline (até 3 opções)
- Opção A: ...
- Opção B: ...
- Opção C: ...
*Regra: até 5 termos; incluir cargo-alvo e variações de mercado; testar 10-15 dias.*

## Sobre (versão pronta para colar)
[texto]

## Experiências reescritas
### [Cargo de mercado] | [Empresa] | [Período]
- ...
- ...
**Resultados/projetos:** ...
**Palavras-chave cobertas:** ...

## Skills sugeridas (LinkedIn)
- ...

## Idiomas / Localização / Configurações
- ...

## Plano de teste e engajamento (15 min/dia)
- Semana 1-2: ...
- O que medir: visitas ao perfil, aparições em buscas, convites, mensagens, entrevistas.
- Se não converter em 10-15 dias: trocar headline/palavras-chave e revisar vagas-alvo.
```

### 5) Regras de qualidade

- **Sem invenção**: não criar empresas, cargos, métricas, certificações, idiomas ou resultados. Use `[CONFIRMAR]`.
- **Sem promessas**: "vencer o LinkedIn" = melhorar aderência/busca/clareza; não garantir emprego.
- **Defensabilidade**: toda keyword incluída deve poder ser explicada em entrevista.
- **Contexto BR**: perfil principal em PT-BR; pode incluir termos EN usados pelo mercado.
- **Especificidade > clichê**: evitar "proativo, comprometido"; preferir ferramentas, processos, entregas, métricas.
- **Respeito ao usuário**: sugerir nomenclatura de mercado com base em atividades, alertar cautela se emprego atual.

## Atalhos de uso

- Se usuário pedir só headline: entregar 3 opções + justificativa + keywords usadas.
- Se pedir só "Sobre": entregar versão pronta + checklist do que foi coberto.
- Se pedir análise de vaga: extrair requisitos, mapear aderência, sugerir ajustes no perfil.
- Se pedir plano de engajamento: rotina diária simples (comentar, conectar, compartilhar, mensagens contextuais), sem spam.
