[index.html](https://github.com/user-attachments/files/30483103/index.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Caminhos do JECRIM</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        .crt { background: linear-gradient(rgba(18, 16, 16, 0) 50%, rgba(0, 0, 0, 0.25) 50%), linear-gradient(90deg, rgba(255, 0, 0, 0.06), rgba(0, 255, 0, 0.02), rgba(0, 0, 255, 0.06)); background-size: 100% 4px, 3px 100%; }
        .btn-selected { border: 2px solid #34d399 !important; background-color: #064e3b !important; }
        body { background-color: #020617; }
    </style>
</head>
<body class="bg-slate-950 text-green-400 font-mono p-4 min-h-screen flex flex-col items-center">

    <div class="max-w-2xl w-full crt p-8 rounded-xl border border-green-800 shadow-2xl bg-slate-950">
        <!-- BLOQUEIO DE ARQUITETURA: Título mantido -->
        <h1 class="text-3xl font-bold mb-6 text-center text-green-300 tracking-widest">CAMINHOS DO JECRIM</h1>
        
        <div id="game-ui">
            <!-- BLOQUEIO DE ARQUITETURA: Barra de status -->
            <div id="stats" class="flex justify-between mb-4 text-sm border-b border-green-800 pb-2">
                <span>Acertos: <span id="hits">0</span></span>
                <span>Erros: <span id="misses">0</span></span>
                <span>Caso: <span id="progress">1</span>/10</span>
            </div>
            <div id="scenario-text" class="mb-6 text-lg min-h-[120px] text-white font-semibold leading-relaxed"></div>
            <div id="choices-container" class="space-y-3"></div>
            
            <div id="nav-container" class="mt-8 flex gap-4">
                <button id="explanation-btn" class="flex-1 bg-blue-900 py-3 rounded text-white font-bold hidden hover:bg-blue-800 transition">Ver Explicação Jurídica</button>
                <button id="next-btn" class="bg-green-800 px-6 py-3 rounded text-white font-bold hidden">Confirmar e Próximo →</button>
            </div>
        </div>

        <div id="results-ui" class="hidden text-center p-8">
            <h2 class="text-2xl mb-4 text-white">Fim da Rodada!</h2>
            <p id="final-score" class="text-xl mb-4"></p>
            <button id="review-errors-btn" onclick="game.showErrorHistory()" class="bg-yellow-700 w-full py-3 mb-4 rounded text-white font-bold hover:bg-yellow-600 hidden">Rever meus Erros</button>
            <button onclick="location.reload()" class="bg-green-700 w-full py-4 rounded text-white font-bold hover:bg-green-600">Reiniciar Treinamento</button>
        </div>
    </div>

    <!-- Modal -->
    <div id="modal" class="fixed inset-0 bg-black bg-opacity-90 items-center justify-center p-4 hidden z-50">
        <div class="bg-slate-900 p-6 rounded-lg max-w-lg border border-green-500 overflow-y-auto max-h-[80vh] text-white">
            <h2 id="modal-title" class="text-xl font-bold mb-4 text-green-300">O que diz a lei</h2>
            <div id="modal-content" class="text-sm space-y-4"></div>
            <button id="close-modal" class="mt-6 w-full bg-green-700 py-3 rounded font-bold uppercase hover:bg-green-600">Entendido</button>
        </div>
    </div>

    <script>
        const fullBank = [
            { text: "Um credor encontra o devedor na rua e arranca o celular dele à força para se pagar.", options: ["Exercício arbitrário das próprias razões", "Furto", "Apropriação indébita"], correct: "Exercício arbitrário das próprias razões", explanation: { lei: "Art. 345 do CP", onde: "Via pública ou local onde a pretensão é exercida.", punicao: "Detenção de 15 dias a 1 mês ou multa.", dec: "Trata-se de alguém que possui um direito legítimo, mas usa a autotutela para obtê-lo.", diff: "Diferente de Furto (não há intenção de lucro ilícito, mas de satisfazer dívida)." }},
            { text: "Um vizinho, irritado com desavenças antigas, joga lixo no quintal do outro.", options: ["Dano", "Exercício arbitrário", "Vias de fato"], correct: "Dano", explanation: { lei: "Art. 163 do CP", onde: "Imóvel alheio.", punicao: "Detenção de 1 a 6 meses ou multa.", dec: "Trata-se da deterioração da propriedade alheia com o fim de causar prejuízo.", diff: "Diferente de Exercício Arbitrário, pois aqui não há dívida ou pretensão sendo cobrada." }},
            { text: "Durante uma briga de bar, alguém desfere um empurrão que causa desequilíbrio.", options: ["Vias de fato", "Ameaça", "Lesão corporal leve"], correct: "Vias de fato", explanation: { lei: "Art. 21 da LCP", onde: "Qualquer lugar.", punicao: "Prisão simples de 15 dias a 3 meses ou multa.", dec: "Trata-se de condutas de agressão física que não resultam em lesão.", diff: "Diferente de Lesão Corporal (que exige ofensa à integridade física)." }},
            { text: "Uma pessoa ameaça agredir fisicamente um vizinho após discussão por causa de barulho.", options: ["Ameaça", "Vias de fato", "Injúria"], correct: "Ameaça", explanation: { lei: "Art. 147 do CP", onde: "Qualquer lugar.", punicao: "Detenção de 1 a 6 meses ou multa.", dec: "Trata-se de prometer um mal injusto e grave a alguém.", diff: "Diferente de Vias de Fato, onde a agressão já ocorreu." }},
            { text: "Pessoa mantém cão perigoso solto na calçada sem focinheira.", options: ["Omissão de cautela", "Dano", "Exercício arbitrário"], correct: "Omissão de cautela", explanation: { lei: "Art. 31 da LCP", onde: "Lugares públicos ou privados.", punicao: "Prisão simples de 10 dias a 2 meses ou multa.", dec: "Trata-se da negligência em guardar animal perigoso.", diff: "Diferente de lesão corporal culposa." }},
            { text: "Alguém encontra um relógio valioso na calçada e se recusa a devolver ao dono, mesmo sabendo quem é.", options: ["Apropriação de coisa achada", "Furto", "Estelionato"], correct: "Apropriação de coisa achada", explanation: { lei: "Art. 169 do CP", onde: "Qualquer lugar.", punicao: "Detenção de 1 mês a 1 ano ou multa.", dec: "Trata-se de encontrar algo perdido e não devolver.", diff: "Diferente de Furto, pois o objeto já estava perdido." }},
            { text: "Um cliente em um restaurante consome uma refeição completa e sai do local sem realizar o pagamento.", options: ["Fraude em refeição", "Furto", "Estelionato"], correct: "Fraude em refeição", explanation: { lei: "Art. 176 do CP", onde: "Estabelecimentos comerciais.", punicao: "Detenção de 15 dias a 2 meses ou multa.", dec: "Trata-se de consumir serviço com a intenção deliberada de não pagar.", diff: "Diferente de estelionato, que exige artifício ou fraude para induzir a erro." }},
            { text: "Alguém desacatando um guarda de trânsito durante uma multa, chamando-o de 'incompetente e burro'.", options: ["Desacato", "Injúria", "Ameaça"], correct: "Desacato", explanation: { lei: "Art. 331 do CP", onde: "Local público durante o exercício da função.", punicao: "Detenção de 6 meses a 2 anos ou multa.", dec: "Trata-se de ofender funcionário público no exercício de suas atribuições.", diff: "Diferente de Injúria simples, pois é agravado pela função do agente." }},
            { text: "Pessoa que abre carta enviada por correio endereçada a outra pessoa por curiosidade.", options: ["Violação de correspondência", "Dano", "Invasão de dispositivo"], correct: "Violação de correspondência", explanation: { lei: "Art. 151 do CP", onde: "Qualquer lugar.", punicao: "Detenção de 1 a 6 meses ou multa.", dec: "Trata-se de violar o sigilo de carta ou mensagem alheia.", diff: "Diferente de violação de domicílio." }},
            { text: "Pessoa que entra em propriedade rural sem permissão, mesmo sem arrombar portas.", options: ["Violação de domicílio", "Dano", "Exercício arbitrário"], correct: "Violação de domicílio", explanation: { lei: "Art. 150 do CP", onde: "Habitação ou dependência alheia.", punicao: "Detenção de 1 a 3 meses ou multa.", dec: "Trata-se de entrar ou permanecer em local alheio contra a vontade do dono.", diff: "Diferente de Dano, pois não exige destruição." }},
            { text: "Fazer trotes repetidos para serviço de emergência (190).", options: ["Perturbação", "Ameaça", "Injúria"], correct: "Perturbação", explanation: { lei: "Art. 65 da LCP", onde: "Qualquer lugar.", punicao: "Prisão simples de 15 dias a 2 meses ou multa.", dec: "Trata-se de perturbar alguém por acinte ou motivo reprovável.", diff: "Diferente de Ameaça." }},
            { text: "Pessoa que se masturba em local público (praça ou ponto de ônibus).", options: ["Ato obsceno", "Importunação sexual", "Dano"], correct: "Ato obsceno", explanation: { lei: "Art. 233 do CP", onde: "Lugar público.", punicao: "Detenção de 3 meses a 1 ano ou multa.", dec: "Trata-se de praticar obscenidade em local público, atingindo a coletividade.", diff: "Diferente de Importunação Sexual, que exige direcionamento a pessoa específica." }},
            { text: "Pessoa picha o muro de uma escola pública.", options: ["Dano ao patrimônio público", "Dano simples", "Vias de fato"], correct: "Dano ao patrimônio público", explanation: { lei: "Art. 163, parágrafo único, do CP", onde: "Patrimônio público.", punicao: "Detenção de 6 meses a 3 anos e multa.", dec: "Trata-se da deterioração de patrimônio público.", diff: "Diferente de Dano simples, pois o patrimônio público possui proteção agravada." }},
            { text: "Alguém acusa falsamente um vizinho de ter cometido um crime de furto.", options: ["Calúnia", "Injúria", "Difamação"], correct: "Calúnia", explanation: { lei: "Art. 138 do CP", onde: "Qualquer lugar.", punicao: "Detenção de 6 meses a 2 anos ou multa.", dec: "Trata-se de imputar falsamente um fato definido como crime a alguém.", diff: "Diferente de Injúria, que ofende a honra subjetiva." }},
            { text: "Pessoa espalha mentiras sobre a honestidade sexual de outra em um grupo de bairro.", options: ["Difamação", "Calúnia", "Injúria"], correct: "Difamação", explanation: { lei: "Art. 139 do CP", onde: "Qualquer lugar.", punicao: "Detenção de 3 meses a 1 ano ou multa.", dec: "Trata-se de imputar fato ofensivo à reputação.", diff: "Diferente de Calúnia, pois não se imputa um crime." }},
            { text: "Pessoa chama a outra de 'imbecil' na frente de várias pessoas.", options: ["Injúria", "Calúnia", "Difamação"], correct: "Injúria", explanation: { lei: "Art. 140 do CP", onde: "Qualquer lugar.", punicao: "Detenção de 1 a 6 meses ou multa.", dec: "Trata-se de ofender a dignidade ou o decoro.", diff: "Diferente de Difamação, que imputa um fato." }},
            { text: "Pessoa que corta a água ou luz de um inquilino para forçar a saída.", options: ["Exercício arbitrário", "Dano", "Violação de domicílio"], correct: "Exercício arbitrário", explanation: { lei: "Art. 345 do CP", onde: "Imóvel.", punicao: "Detenção de 15 dias a 1 mês ou multa.", dec: "Trata-se de fazer justiça pelas próprias mãos.", diff: "Diferente de Dano." }},
            { text: "Pessoa que estaciona o carro na frente da garagem alheia impedindo a saída.", options: ["Perturbação", "Exercício arbitrário", "Dano"], correct: "Perturbação", explanation: { lei: "Art. 42 da LCP", onde: "Via pública ou habitação.", punicao: "Prisão simples de 15 dias a 3 meses.", dec: "Trata-se de ato que incomoda o sossego alheio.", diff: "Diferente de Vias de Fato." }},
            { text: "Alguém que promete curar doenças graves mediante pagamento.", options: ["Charlatanismo", "Estelionato", "Injúria"], correct: "Charlatanismo", explanation: { lei: "Art. 283 do CP", onde: "Qualquer lugar.", punicao: "Detenção de 3 meses a 1 ano ou multa.", dec: "Trata-se de exercitar a medicina ou cura de forma fraudulenta.", diff: "Diferente de estelionato." }},
            { text: "Alguém que remove as cercas de um terreno para ampliar a sua área.", options: ["Dano", "Exercício arbitrário", "Violação de domicílio"], correct: "Dano", explanation: { lei: "Art. 163 do CP", onde: "Terreno.", punicao: "Detenção de 1 a 6 meses ou multa.", dec: "Trata-se da destruição de divisas ou bens.", diff: "Diferente de exercício arbitrário." }}
        ];

        const game = {
            currentIndex: 0,
            score: { hits: 0, misses: 0 },
            errorHistory: [],
            batch: [],
            selectedAnswer: null,

            init() {
                this.batch = [...fullBank].sort(() => 0.5 - Math.random()).slice(0, 10);
                this.render();
            },

            render() {
                this.selectedAnswer = null;
                const current = this.batch[this.currentIndex];
                document.getElementById('scenario-text').textContent = current.text;
                document.getElementById('progress').textContent = this.currentIndex + 1;
                document.getElementById('explanation-btn').classList.add('hidden');
                document.getElementById('next-btn').classList.add('hidden');
                
                const cont = document.getElementById('choices-container');
                cont.innerHTML = '';
                [...current.options].sort(() => 0.5 - Math.random()).forEach((opt) => {
                    const btn = document.createElement('button');
                    btn.className = "w-full text-left p-4 border border-green-800 rounded transition font-bold hover:bg-green-900";
                    btn.textContent = opt;
                    btn.onclick = (e) => {
                        document.querySelectorAll('#choices-container button').forEach(b => b.classList.remove('btn-selected'));
                        btn.classList.add('btn-selected');
                        this.selectedAnswer = opt;
                        document.getElementById('explanation-btn').classList.remove('hidden');
                        document.getElementById('next-btn').classList.remove('hidden');
                    };
                    cont.appendChild(btn);
                });
            },

            showExplanation() {
                const e = this.batch[this.currentIndex].explanation;
                document.getElementById('modal-title').textContent = "O que diz a lei";
                document.getElementById('modal-content').innerHTML = `
                    <p><strong>Artigo:</strong> ${e.lei}</p>
                    <p><strong>Onde acontece:</strong> ${e.onde}</p>
                    <p><strong>A punição:</strong> ${e.punicao}</p>
                    <p><strong>Como a Justiça decide:</strong> ${e.dec}</p>
                    <div class="border-t border-green-700 pt-4 mt-4">
                        <h4 class="font-bold text-green-300">Diferença para outros crimes</h4>
                        <p>${e.diff}</p>
                    </div>
                `;
                document.getElementById('modal').style.display = 'flex';
            },

            showErrorHistory() {
                if (this.errorHistory.length === 0) return;
                document.getElementById('modal-title').textContent = "Revisão dos Seus Erros";
                let html = '<div class="space-y-6">';
                this.errorHistory.forEach((item, idx) => {
                    html += `<div class="border-b border-green-700 pb-4">
                        <p class="font-bold text-white mb-2">${idx+1}. ${item.text}</p>
                        <p class="text-xs text-green-400">Resposta dada: ${item.given} | Correta: ${item.correct}</p>
                    </div>`;
                });
                html += '</div>';
                document.getElementById('modal-content').innerHTML = html;
                document.getElementById('modal').style.display = 'flex';
            },

            next() {
                if(this.selectedAnswer !== this.batch[this.currentIndex].correct) {
                    this.score.misses++;
                    this.errorHistory.push({
                        text: this.batch[this.currentIndex].text,
                        given: this.selectedAnswer,
                        correct: this.batch[this.currentIndex].correct
                    });
                } else {
                    this.score.hits++;
                }

                document.getElementById('hits').textContent = this.score.hits;
                document.getElementById('misses').textContent = this.score.misses;
                
                if(this.currentIndex < 9) { 
                    this.currentIndex++; 
                    this.render(); 
                } else {
                    document.getElementById('game-ui').classList.add('hidden');
                    document.getElementById('results-ui').classList.remove('hidden');
                    document.getElementById('final-score').textContent = `Você acertou ${this.score.hits} de 10 casos nesta rodada.`;
                    if(this.score.misses > 0) document.getElementById('review-errors-btn').classList.remove('hidden');
                }
            }
        };

        document.getElementById('explanation-btn').onclick = () => game.showExplanation();
        document.getElementById('next-btn').onclick = () => game.next();
        document.getElementById('close-modal').onclick = () => document.getElementById('modal').style.display = 'none';

        window.onload = () => game.init();
    </script>
</body>
</html>
