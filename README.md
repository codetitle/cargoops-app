# CargoOps — MSFS 2024 Fleet, Flight & ROI Tracker

Aplicativo desktop + painel web para gerenciamento completo de empresas, aeronaves, voos, manutenções, rendas passivas e ROI no **Microsoft Flight Simulator 2024 (Modo Carreira)**.

---

## Downloads
- **Aplicativo Windows (`CargoOps.exe`):** baixe na aba **[Releases](../../releases/latest)** deste repositório.
- **Painel Web:** [https://cargoops-backend.onrender.com/app](https://cargoops-backend.onrender.com/app)

---

## Como Instalar e Usar

1. Baixe o arquivo **`CargoOps.exe`** na seção **Releases** (não precisa instalar Python nem dependências).
2. Coloque o `CargoOps.exe` em uma pasta dedicada (ex: `C:\CargoOps\CargoOps.exe`).
3. Abra o **CargoOps.exe**:
   - Na primeira execução, clique em **Criar Conta Grátis** (ou faça login com seu e-mail e senha).
   - O aplicativo já se conecta automaticamente ao servidor em nuvem.
4. Abra o **Microsoft Flight Simulator 2024** no Modo Carreira.
5. No CargoOps, clique em **▶ Iniciar Rastreador de Voo**:
   - O rastreador conecta via **SimConnect** e ativa o **OCR automático**.
   - **Voos:** detecta decolagem, rota (ICAO), duração, combustível consumido, horas de motor e pagamento pós-voo automaticamente.
   - **Saldo e Visão Geral:** sincroniza saldo da conta, nível, reputação e resumo de 7 dias ao passar pela Sede / Visão Geral.
   - **Manutenção Manual:** ao fazer Check-up, Manutenção delegada ou Lavagem manualmente, o CargoOps lê o popup de confirmação e lança o custo na empresa aberta.
   - **Manutenção Automática (opcional):** botão dedicado para automatizar check-ups/lavagem sem duplicar lançamentos com o rastreador.

---

## Atualizações Automáticas (Auto-Update)

- Sempre que uma nova versão for publicada, o próprio **CargoOps.exe** exibirá um banner **"Nova versão disponível"** no topo da janela.
- Clique em **⬇ Atualizar Agora** para baixar e atualizar o aplicativo automaticamente.

---

## Requisitos do Sistema

- **Windows 10 / Windows 11 (64-bit)**
- **Microsoft Flight Simulator 2024**
- Pacote de idioma OCR do Windows ativo (Português ou Inglês — já nativo no Windows 10/11).

---

## Aviso sobre Windows Defender / SmartScreen

Como o executável ainda não possui certificado digital comercial, o Windows pode exibir o aviso *"O Windows protegeu o computador"* na primeira execução:
- Clique em **Mais informações** → **Executar assim mesmo**.

---

## Onde ficam salvos os dados locais?

- Sessão e configurações: `%APPDATA%\CargoOps\`
- Logs de voos locais: `%APPDATA%\CargoOps\logs\`

> Todos os seus dados de empresas, voos e finanças ficam salvos com segurança na nuvem vinculados à sua conta.
