---
name: gerar-imagem-gratis-codex
description: Gera imagens raster com o Codex image_gen para qualquer projeto, salva saídas em caminhos determinísticos, valida dimensões e conteúdo, registra manifesto e retoma lotes com checkpoint. Use quando o usuário pedir imagens, ilustrações, capas, páginas de atividades ou variações visuais. Não use para vídeo.
---

# Gerar imagens com Codex

Skill genérica para agentes que precisam criar imagens raster em qualquer projeto.

## Limites e segurança

- Use a ferramenta integrada `image_gen` do Codex.
- Não use MoneyPrinterTurbo para imagens. Ele é um fluxo de vídeo.
- Não prometa uso ilimitado, gratuito ou sem cota. O acesso depende da sessão, plano e limites da ferramenta.
- Não exponha tokens, chaves, arquivos `.env`, dados pessoais ou configurações sensíveis.
- Não apague a imagem original gerada pela ferramenta.
- Não sobrescreva arquivos existentes sem autorização explícita.
- Não crie uma fila externa falsa. Se não houver processo persistente real, informe que a execução é da sessão atual.

## Entradas obrigatórias

Antes de gerar, obtenha ou defina:

1. Objetivo da imagem.
2. Tipo de arquivo: PNG, JPG ou outro formato solicitado.
3. Caminho de saída dentro do projeto.
4. Dimensão ou proporção.
5. Texto literal que deve aparecer, se houver.
6. Elementos obrigatórios e proibidos.
7. Quantidade de imagens.
8. Regra de nomes e ordem do lote.

Se um campo não for informado, use uma suposição segura e registre-a. Pergunte somente quando a omissão mudar materialmente o resultado.

## Fluxo passo a passo

### 1. Inspecionar o projeto

- Localize a raiz do projeto.
- Procure instruções locais, manifesto, diretório de assets e convenção de nomes.
- Verifique se o caminho de saída existe.
- Conte arquivos existentes antes de gerar.
- Preserve arquivos não relacionados.

### 2. Definir o contrato de saída

Registre internamente uma ficha por imagem:

```text
id: identificador estável
prompt: prompt completo enviado ao image_gen
output: caminho final no projeto
format: PNG/JPG
width: largura esperada
height: altura esperada
status: pending|generated|validated|rejected
reason: motivo de rejeição ou regeneração
```

Use nomes determinísticos, por exemplo:

```text
assets/imagens/livro-001/pagina-001.png
assets/imagens/capa-livro-001.png
```

### 3. Montar o prompt

Use esta ordem:

```text
Use case: [uso]
Asset type: [tipo de imagem]
Primary request: [pedido principal]
Scene/backdrop: [cenário ou fundo]
Subject: [sujeito]
Style/medium: [estilo]
Composition/framing: [enquadramento e margens]
Dimensions: [largura]x[altura] px
Text (verbatim): "[texto exato]"
Constraints: [regras obrigatórias]
Avoid: [elementos proibidos]
```

Para imagens infantis de colorir, acrescente:

```text
Preto e branco, contornos pretos grossos, fundo branco, áreas grandes para colorir,
sem cinza, sem sombras, sem hachura, sem marca-d'água, sem logo,
personagens originais, margens seguras, composição vertical.
```

Para alfabetização, acrescente:

- O desenho deve corresponder exatamente à palavra.
- Cada sublinhado representa uma letra.
- A quantidade de lacunas deve ser igual à quantidade de letras removidas.
- Conferir todas as letras, acentos, números e palavras na imagem.
- Não inserir texto não solicitado.

### 4. Gerar um piloto

- Gere uma imagem antes do lote.
- Salve a saída em caminho determinístico.
- Preserve o arquivo original retornado pela ferramenta.
- Confira visualmente assunto, estilo, cortes, margens e texto.
- Confira tecnicamente formato, largura, altura e modo de cor.
- Só amplie o lote quando o piloto estiver aprovado pelo usuário ou pela regra já autorizada do projeto.

### 5. Gerar imagens avulsas

1. Envie um prompt distinto para cada imagem.
2. Aguarde o retorno da ferramenta.
3. Copie a saída para o caminho final.
4. Normalize dimensões se a ferramenta ignorar o tamanho solicitado.
5. Valide a imagem.
6. Atualize o manifesto.

Nunca use a imagem mais recente da pasta como substituto silencioso de outra imagem. Associe cada retorno ao seu `id`.

### 6. Gerar lotes com checkpoint

Use um checkpoint no diretório de saída, por exemplo `.imagegen-checkpoint.json`:

```json
{
  "lastIndex": 0,
  "total": 0,
  "status": "running",
  "updatedAt": "YYYY-MM-DDTHH:mm:ssZ"
}
```

Para cada item:

1. Leia o checkpoint.
2. Pule somente arquivos já validados.
3. Gere o próximo item.
4. Salve o arquivo.
5. Valide a imagem.
6. Grave o checkpoint imediatamente.
7. Registre falha sem apagar arquivos anteriores.

Em erro transitório, use retentativas com espera progressiva. Em erro de cota, pare o lote, registre o horário e informe o total confirmado. Não invente horário de retorno.

### 7. Validação técnica

Valide:

- arquivo legível;
- formato esperado;
- dimensão exata;
- orientação correta;
- proporção correta;
- modo de cor adequado;
- arquivo não vazio;
- caminho dentro do projeto;
- nome determinístico;
- ausência de duplicata indevida.

Se a dimensão estiver errada, normalize para a dimensão do contrato e valide novamente. Se a proporção for incompatível, regenere em vez de distorcer quando a distorção prejudicar o conteúdo.

### 8. Validação visual e semântica

Inspecione cada piloto e duas imagens por bloco. Em lotes críticos, inspecione todas as imagens com texto.

Rejeite e regenere quando houver:

- palavra incompatível com o desenho;
- letra, número ou sílaba errada;
- quantidade de lacunas incorreta;
- texto inventado ou ilegível;
- atividade repetida quando a variação for requisito;
- elemento cortado;
- personagem, logo ou marca protegida;
- sombra, cinza ou hachura proibida;
- composição sem espaço para pintar;
- tema misturado com outro livro.

### 9. Manifesto

Mantenha um manifesto no projeto, como `imagegen-manifest.jsonl`. Uma linha por imagem:

```json
{"id":"pagina-001","output":"assets/pagina-001.png","width":1086,"height":1448,"status":"validated","attempts":1,"reason":null}
```

Não registre prompts que contenham segredos. Registre motivo de rejeição e regeneração.

### 10. Entrega

Informe somente:

- quantidade gerada;
- quantidade validada;
- quantidade pendente;
- caminho dos arquivos;
- checkpoint e manifesto;
- erro real, se houver.

Não diga que o lote terminou enquanto houver itens pendentes ou não validados.

## Checklist reutilizável

- [ ] A ferramenta foi `image_gen` do Codex.
- [ ] A saída pertence ao projeto correto.
- [ ] O caminho e o nome são determinísticos.
- [ ] O piloto foi gerado e validado.
- [ ] A dimensão final foi conferida.
- [ ] O texto foi conferido visualmente.
- [ ] A imagem corresponde ao prompt.
- [ ] O manifesto foi atualizado.
- [ ] O checkpoint foi atualizado após cada item.
- [ ] Falhas e retentativas foram registradas sem apagar imagens válidas.
- [ ] Nenhum segredo foi impresso ou salvo.

## Antipadrões

- Gerar vídeo quando o pedido é imagem.
- Usar MoneyPrinterTurbo como gerador de imagens.
- Dizer que a geração é ilimitada ou sempre gratuita.
- Gerar milhares de arquivos sem piloto e amostragem.
- Regravar arquivo existente sem autorização.
- Misturar imagens de projetos diferentes.
- Usar fallback por "PNG mais recente" sem associação por identificador.
- Atualizar checkpoint antes de salvar e validar o arquivo.
- Declarar conclusão com itens pendentes.

## Critério de conclusão

A tarefa termina somente quando cada item autorizado existe no caminho previsto, possui dimensão e formato válidos, passou na validação visual e semântica aplicável, está registrado no manifesto e o checkpoint confirma o fim do lote.
