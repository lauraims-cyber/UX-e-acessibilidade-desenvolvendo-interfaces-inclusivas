# UX-e-acessibilidade-desenvolvendo-interfaces-inclusivas<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Desafio: Estabilidade de Leitura</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #0f172a;
            color: #f8fafc;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            background-color: #1e293b;
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.3);
            width: 100%;
            max-width: 450px;
            text-align: center;
        }

        h1 {
            font-size: 1.5rem;
            margin-bottom: 10px;
            color: #38bdf8;
        }

        p {
            color: #94a3b8;
            font-size: 0.95rem;
            margin-bottom: 20px;
        }

        .btn-leitura {
            background-color: #38bdf8;
            color: #0f172a;
            border: none;
            padding: 12px 24px;
            font-size: 1rem;
            font-weight: bold;
            border-radius: 6px;
            cursor: pointer;
            transition: all 0.2s ease;
            width: 100%;
        }

        .btn-leitura:hover {
            background-color: #7dd3fc;
        }

        /* Estado desabilitado protetor */
        .btn-leitura:disabled {
            background-color: #334155;
            color: #64748b;
            cursor: not-allowed;
        }

        .status-painel {
            margin-top: 25px;
            padding: 15px;
            background-color: #0f172a;
            border-radius: 8px;
            min-height: 120px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            border: 1px solid #334155;
        }

        .log-sistema {
            font-size: 0.8rem;
            color: #e2e8f0;
            margin-top: 10px;
            font-family: monospace;
            background: #1e293b;
            padding: 4px 8px;
            border-radius: 4px;
            width: 100%;
            text-align: left;
        }

        .carregando {
            color: #fbbf24;
            font-weight: bold;
        }

        .sucesso {
            color: #34d399;
            font-weight: bold;
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>Simulador de Leitura Estável</h1>
        <p>Teste cliques rápidos e repetidos no botão abaixo para ver a proteção em ação.</p>
        
        <button id="btnIniciar" class="btn-leitura">Iniciar Leitura de Dados</button>

        <div class="status-painel">
            <div id="txtResultado">Aguardando comando...</div>
            <div id="txtLog" class="log-sistema">Histórico: Nenhuma leitura iniciada.</div>
        </div>
    </div>

    <script>
        const btnIniciar = document.getElementById('btnIniciar');
        const txtResultado = document.getElementById('txtResultado');
        const txtLog = document.getElementById('txtLog');

        // Controlador para cancelar requisições/leituras anteriores
        let controladorAbortar = null;
        let contadorLeitura = 0;

        // Função que simula uma leitura assíncrona (como um fetch de API)
        function realizarLeituraSimulada(idLeitura, sinal) {
            return new Promise((resolve, reject) => {
                // Simula um atraso de 2 segundos na leitura
                const timeoutId = setTimeout(() => {
                    resolve(`Conteúdo da Leitura #${idLeitura} carregado com sucesso!`);
                }, 2000);

                // Se o sinal de abortar for disparado, limpa o timeout e rejeita a Promise
                sinal.addEventListener('abort', () => {
                    clearTimeout(timeoutId);
                    reject(new DOMException('Leitura cancelada pelo usuário.', 'AbortError'));
                });
            });
        }

        async function gerenciarLeitura() {
            // 1. Se já existir uma leitura em andamento, cancela a anterior imediatamente
            if (controladorAbortar) {
                controladorAbortar.abort();
                txtLog.innerText = `Histórico: Leitura anterior foi substituída.`;
            }

            // 2. Cria um novo controlador para a leitura atual
            controladorAbortar = new AbortController();
            const { signal } = controladorAbortar;

            contadorLeitura++;
            const leituraAtual = contadorLeitura;

            // 3. Aplica os ajustes visuais de segurança
            btnIniciar.disabled = true; // Impede cliques físicos múltiplos simultâneos
            txtResultado.innerHTML = `<span class="carregando">Lendo dados da tentativa #${leituraAtual}...</span>`;

            try {
                // Executa a leitura passando o sinal de cancelamento
                const resultado = await realizarLeituraSimulada(leituraAtual, signal);
                
                // Se deu certo, exibe o resultado
                txtResultado.innerHTML = `<span class="sucesso">${resultado}</span>`;
                txtLog.innerText = `Histórico: Tentativa #${leituraAtual} finalizada.`;

            } catch (erro) {
                // Trata o cancelamento para não quebrar o código com erros no console
                if (erro.name === 'AbortError') {
                    console.log(`A leitura #${leituraAtual} foi cancelada com sucesso.`);
                } else {
                    txtResultado.innerText = "Erro ao realizar a leitura.";
                }
            } finally {
                // 4. Garante que o botão volte a ficar ativo após o término (sucesso ou falha)
                // Só reabilita se for a última leitura gerada, mantendo a consistência
                if (leituraAtual === contadorLeitura) {
                    btnIniciar.disabled = false;
                }
            }
        }

        // Ouvinte do evento de clique
        btnIniciar.addEventListener('click', gerenciarLeitura);
    </script>
</body>
</html>
