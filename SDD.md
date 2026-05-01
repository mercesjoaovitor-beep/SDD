# Sound Design Document - Escape Rush

## Índice
1. [Objetivo do Documento](#objetivo-do-documento)
2. [Visão Geral da Proposta Sonora](#visão-geral-da-proposta-sonora)
3. [Objetivos do Áudio](#objetivos-do-áudio)
4. [Biblioteca de Áudio](#biblioteca-de-áudio)
5. [Papel de Cada Elemento Sonoro](#papel-de-cada-elemento-sonoro)
6. [Fluxo Sonoro da Experiência](#fluxo-sonoro-da-experiência)
7. [Função do Som na Jogabilidade](#função-do-som-na-jogabilidade)
8. [Diretrizes de Mixagem](#diretrizes-de-mixagem)
9. [Coerência Estética Sonora](#coerência-estética-sonora)
10. [Limitações Atuais](#limitações-atuais)
11. [Melhorias Futuras Sugeridas](#melhorias-futuras-sugeridas)
12. [Resumo](#resumo)

---

## Objetivo do Documento

Este documento descreve o design sonoro do jogo **Escape Rush**, detalhando o papel da música e dos efeitos sonoros na experiência de gameplay. Serve como referência para desenvolvimento, implementação e expansão do sistema de áudio.

---

## Visão Geral da Proposta Sonora

O jogo possui uma proposta sonora **dinâmica e orientada à tensão**, coerente com sua natureza de corrida intensa (Obby Runner).

O áudio foi projetado para cumprir três funções principais:
- **Reforçar a sensação de urgência e velocidade**
- **Fornecer feedback imediato das ações do jogador**
- **Indicar claramente momentos críticos** (perigo, erro, progresso)

Diferente de jogos mais calmos, aqui o som é **essencial para transmitir pressão constante**, acompanhando a Zona de Perigo.

---

## Objetivos do Áudio

O design sonoro busca:

| Objetivo | Descrição |
|----------|-----------|
| **Tensão Crescente** | Sustentar uma ambientação de tensão progressiva |
| **Reforço de Ações Positivas** | Feedback sonoro ao coletar energéticos |
| **Alerta de Perigo** | Avisar sobre a aproximação da Zona de Perigo |
| **Comunicação de Falha** | Marcar morte/erro de forma impactante |
| **Clareza Auditiva** | Manter inteligibilidade mesmo com gameplay rápida |

---

## Biblioteca de Áudio

### Música

| Arquivo | Tipo | Função | Status |
|---------|------|--------|--------|
| [Trilha Principal](https://www.youtube.com/watch?v=y5QaCpZhgzs) | Trilha de Fundo | Ambientação principal da partida | ✅ Implementado |

### Efeitos Sonoros (SFX)

| Arquivo | Tipo | Função | Duração | Status |
|---------|------|--------|---------|--------|
| [Checkpoint](https://www.youtube.com/watch?v=VaN5aiO3Qcg) | SFX | Feedback de progresso | ~0.5s | ✅ Implementado |
| [Energético](https://www.youtube.com/watch?v=WbC6zuKfUUc) | SFX | Feedback de coleta de item | ~0.3s | ✅ Implementado |
| [Asa Delta](https://www.youtube.com/watch?v=wfEm-d8_WEs) | SFX | Feedback de power-up voador | ~0.4s | ✅ Implementado |
| [Yoshi](https://www.youtube.com/watch?v=JPdnnA11Duw) | SFX | Feedback de pulo/salto | ~0.2s | ✅ Implementado |
| `sounds/death.wav` | SFX | Feedback de morte | ~0.6s | ✅ Implementado |

---

## Papel de Cada Elemento Sonoro

### 🎵 Música de Fundo

**Descrição:** A trilha principal acompanha o jogador durante a corrida, aumentando gradualmente a intensidade.

**Funções:**
- Manter o ritmo da gameplay
- Evitar sensação de vazio
- Aumentar a tensão conforme o progresso

**Parâmetros Técnicos:**
- Loop contínuo durante partida
- Fade in ao iniciar corrida (1s)
- Fade out ao morrer (0.5s)

---

### 🚨 Música de Alerta

**Descrição:** Ativada quando a Zona de Perigo está próxima.

**Funções:**
- Gerar urgência imediata
- Indicar risco sem depender apenas de elementos visuais

**Parâmetros Técnicos:**
- Triggers: Zona de Perigo aproximando
- Volume: +3dB acima da música normal
- Duração: Contínua enquanto em perigo

---

### ⭐ Som de Energético

**Descrição:** Disparado ao coletar um item.

**Funções:**
- Feedback positivo
- Reforçar sensação de ganho de vantagem

**Parâmetros Técnicos:**
- Duração: ~0.3s
- Pitch: Alto (indicar positividade)
- Volume: -5dB (não competir com outros SFX)

---

### ⚠️ Som da Zona de Perigo

**Descrição:** Som contínuo ou pulsante quando a zona está próxima.

**Funções:**
- Criar pressão psicológica
- Avisar o jogador sem precisar olhar para trás

**Parâmetros Técnicos:**
- Tipo: Pulsante/cíclico
- Frequência: 1-2 pulsos por segundo
- Volume: Progressivo (aumenta conforme zona aproxima)

---

### 💀 Som de Morte

**Descrição:** Reproduzido ao ser alcançado pela Zona de Perigo ou falhar.

**Funções:**
- Marcar claramente o fim da tentativa
- Gerar impacto imediato

**Parâmetros Técnicos:**
- Duração: ~0.6s
- Volume: Máximo (0dB)
- Pitch: Baixo (indicar falha)

---

### 🏁 Som de Checkpoint

**Descrição:** Ativado ao alcançar um marco.

**Funções:**
- Indicar progresso
- Gerar sensação de segurança momentânea

**Parâmetros Técnicos:**
- Duração: ~0.5s
- Pitch: Médio-Alto (indicar sucesso)
- Volume: -3dB

---

## Fluxo Sonoro da Experiência

O fluxo sonoro do jogo ocorre da seguinte forma:

```
┌─────────────────────────────────────────────────────┐
│ 1. LOBBY                                             │
│ - Som ambiente leve ou silêncio                     │
│ - Menu sfx (cliques) - FUTURO                       │
└────────────┬────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────┐
│ 2. INÍCIO DA PARTIDA                                 │
│ - Music fade in (1s)                               │
│ - Trilha principal inicia                          │
└────────────┬────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────┐
│ 3. CORRIDA (Zona de Perigo distante)                │
│ - Música principal em loop                         │
│ - SFX de ações: energético, checkpoint, asa delta  │
│ - Volume estável                                   │
└────────────┬────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────┐
│ 4. ALERTA (Zona de Perigo próxima)                   │
│ - Música de alerta ou intensificação               │
│ - Som pulsante da zona                             │
│ - Volume progressivo                               │
└────────────┬────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────┐
│ 5. MORTE ou SUCESSO                                  │
│ - Music fade out (0.5s)                            │
│ - Som de morte OU sons de vitória                  │
│ - Transição para resultado                         │
└────────────┬────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────┐
│ 6. RETORNO AO LOBBY                                  │
│ - Silêncio ou som ambiente leve                    │
└─────────────────────────────────────────────────────┘
```

---

## Função do Som na Jogabilidade

O áudio impacta diretamente a experiência:

| Aspecto | Impacto |
|--------|--------|
| **Tempo de Reação** | Sons agudos alertam o jogador instantaneamente |
| **Comunicação de Perigo** | Avisos auditivos funcionam sem necessidade visual |
| **Reforço de Recompensas** | SFX positivos motivam ações corretas |
| **Imersão** | Trilha contínua mergulha o jogador na tensão |
| **Intensidade** | Progressão sonora espelha aumento de dificuldade |
| **Feedback Tátil Virtual** | Sons de impacto simulam "sensação" de ação |

---

## Diretrizes de Mixagem

Para manter clareza e eficiência auditiva:

### Hierarquia de Volume
1. **Alertas críticos** (som de morte, zona de perigo): 0dB
2. **SFX normais** (energético, checkpoint): -5dB
3. **Música principal**: -10dB a -15dB

### Regras Gerais
- Efeitos (SFX) devem ser **mais altos que a música**
- Som de perigo deve se destacar **progressivamente**
- Música não deve **competir com alertas**
- Evitar **sobreposição excessiva de sons rápidos**
- Sons de ação devem ser **curtos e objetivos** (<1s)

### Técnicas Aplicadas
- **Ducking**: Reduzir música quando SFX prioritários ativam
- **Panning**: Posicionar sons no espaço 3D quando apropriado
- **EQ**: Realçar frequências médias-altas para alertas
- **Reverb**: Mínimo (ambiente seco para clareza)

---

## Coerência Estética Sonora

O estilo sonoro segue princípios consistentes:

- ✓ **Sons rápidos e responsivos** (feedback imediato)
- ✓ **Trilha eletrônica/dinâmica** (compatível com tema moderno)
- ✓ **Foco em ritmo e tensão** (acompanha gameplay)
- ✓ **Pouca complexidade, alta eficiência** (minimalista e efetivo)
- ✓ **Tons digitais/sintéticos** (unidade visual com gameplay)

---

## Limitações Atuais

O jogo pode não possuir atualmente:

- ❌ Variação musical por mapa/fase
- ❌ Efeitos no menu (cliques, confirmações)
- ❌ Sistema de controle de volume detalhado
- ❌ Múltiplas camadas de ambientação
- ❌ Transições sonoras avançadas
- ❌ Som ambiental para diferentes cenários
- ❌ Variação de SFX por tipo de obstáculo

---

## Melhorias Futuras Sugeridas

### Priority 1 (Alto)
- [ ] Adicionar som de interface (cliques, seleção, confirmação)
- [ ] Implementar controle separado de volume (música/SFX/master)
- [ ] Criar trilha específica para lobby
- [ ] Sistema de muting/desmuting

### Priority 2 (Médio)
- [ ] Adicionar variação sonora conforme velocidade do jogador
- [ ] Incluir efeitos únicos para diferentes obstáculos
- [ ] Melhorar transições entre estados do jogo
- [ ] Som ambiental para diferentes mapas

### Priority 3 (Baixo)
- [ ] Música dinâmica que adapta-se ao progresso
- [ ] Efeitos de áudio 3D espacial
- [ ] Sistema de achievements com feedback sonoro
- [ ] Personalizações de skins com variações sonoras

---

## Resumo

O design sonoro de **Escape Rush** é focado em:
- 🎯 **Ritmo** e urgência
- 📢 **Feedback imediato** das ações
- 🎵 **Tensão progressiva** através da música
- ⚠️ **Alertas claros** de perigo
- 🏆 **Reforço positivo** de progresso

Mesmo com escopo simples, o sistema sonoro é **eficaz e inteligente**, contribuindo diretamente para:
- Intensidade da experiência
- Fluidez e compreensão da gameplay
- Imersão do jogador
- Qualidade geral do jogo

**Próximas fases:** Implementar melhorias Priority 1, testar mixagem em diferentes ambientes, e expandir biblioteca de áudio para novos elementos de gameplay.

---

## Histórico de Versões

| Versão | Data | Autor | Alterações |
|--------|------|-------|-----------|
| 1.0 | 2026-05-01 | mercesjoaovitor-beep | Documento inicial |

---

**Documento confidencial - Escape Rush Sound Design**
**Última atualização: 2026-05-01**
