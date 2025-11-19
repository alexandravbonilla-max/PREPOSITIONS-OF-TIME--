# PREPOSITIONS-OF-TIME--[prep .html](https://github.com/user-attachments/files/23638443/prep.html)
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Preposiciones de Tiempo (in, on, at, since, for)</title>
    <!-- Incluye Tailwind CSS CDN para un estilo moderno y responsivo -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'primary': '#4f46e5', // Indigo 600
                        'secondary': '#f97316', // Orange 500
                        'accent': '#10b981', // Emerald 500
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                }
            }
        }
    </script>
    <style>
        /* Estilos personalizados para el juego */
        .tab-button.active {
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1), 0 1px 3px rgba(0, 0, 0, 0.08);
            transform: translateY(-2px);
            border-bottom: 4px solid var(--tw-color-secondary);
        }
        .draggable {
            cursor: grab;
            transition: transform 0.2s;
        }
        .dropzone {
            border: 2px dashed #9ca3af;
            min-height: 4rem;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 0.5rem;
            border-radius: 0.5rem;
            transition: border-color 0.2s, background-color 0.2s;
        }
        .dropzone.drag-over {
            border-color: #f97316;
            background-color: #fff7ed; /* Orange 50 */
        }
        /* Clase para el mensaje modal */
        .feedback-modal {
            transition: opacity 0.3s ease-in-out;
        }
    </style>
</head>
<body class="bg-gray-50 min-h-screen p-4 sm:p-8 font-sans">

    <!-- Contenedor Principal -->
    <div class="max-w-4xl mx-auto bg-white shadow-2xl rounded-xl overflow-hidden">

        <!-- Cabecera -->
        <header class="bg-primary p-6 text-white text-center rounded-t-xl">
            <h1 class="text-3xl sm:text-4xl font-extrabold mb-1">El Maestro del Tiempo ⏰</h1>
            <p class="text-lg opacity-90">¡Domina las Preposiciones de Tiempo (in, on, at, since, for) con juegos!</p>
        </header>

        <!-- Barra de Navegación (Muchos Botones para Interacción) -->
        <nav class="flex justify-around bg-gray-100 p-2 sm:p-4 border-b border-gray-200">
            <button id="tab-btn-rules" onclick="showTab('rules')" class="tab-button active flex-1 text-center py-3 px-2 mx-1 rounded-lg text-primary hover:bg-primary hover:text-white transition duration-300 font-semibold text-sm sm:text-base border-b-4 border-secondary bg-white">
                📚 Reglas
            </button>
            <button id="tab-btn-match" onclick="showTab('match')" class="tab-button flex-1 text-center py-3 px-2 mx-1 rounded-lg text-primary hover:bg-primary hover:text-white transition duration-300 font-semibold text-sm sm:text-base">
                🕹️ Juego 1: Empareja
            </button>
            <button id="tab-btn-quiz" onclick="showTab('quiz')" class="tab-button flex-1 text-center py-3 px-2 mx-1 rounded-lg text-primary hover:bg-primary hover:text-white transition duration-300 font-semibold text-sm sm:text-base">
                🧠 Juego 2: Trivia
            </button>
        </nav>

        <!-- Contenido de las Pestañas -->
        <main class="p-4 sm:p-8">

            <!-- Pestaña 1: Reglas y Explicación -->
            <section id="tab-rules" class="tab-content">
                <h2 class="text-2xl font-bold text-primary mb-4 border-b pb-2">Guía Rápida de Preposiciones</h2>
                <div class="grid md:grid-cols-2 gap-6">

                    <!-- IN -->
                    <div class="bg-indigo-50 p-4 rounded-lg shadow-md">
                        <h3 class="text-xl font-bold text-primary mb-2">IN (Espacios de Tiempo Grandes)</h3>
                        <ul class="list-disc ml-5 space-y-1 text-gray-700">
                            <li>**Meses:** <span class="font-medium">in July</span>, in October.</li>
                            <li>**Años:** <span class="font-medium">in 2025</span>, in the year 1999.</li>
                            <li>**Estaciones:** <span class="font-medium">in Summer</span>, in Winter.</li>
                            <li>**Periodos Largos:** <span class="font-medium">in the 18th century</span>, in the future.</li>
                            <li>**Partes del día:** <span class="font-medium">in the morning</span>, in the evening.</li>
                        </ul>
                    </div>

                    <!-- ON -->
                    <div class="bg-orange-50 p-4 rounded-lg shadow-md">
                        <h3 class="text-xl font-bold text-secondary mb-2">ON (Días y Fechas Específicas)</h3>
                        <ul class="list-disc ml-5 space-y-1 text-gray-700">
                            <li>**Días:** <span class="font-medium">on Monday</span>, on Friday.</li>
                            <li>**Fechas:** <span class="font-medium">on June 14th</span>, on Christmas Day.</li>
                            <li>**Días Festivos (con "Day"):** <span class="font-medium">on New Year's Day</span>.</li>
                            <li>**Partes del día con fecha/día:** <span class="font-medium">on Friday night</span>.</li>
                        </ul>
                    </div>

                    <!-- AT -->
                    <div class="bg-emerald-50 p-4 rounded-lg shadow-md">
                        <h3 class="text-xl font-bold text-accent mb-2">AT (Punto Específico en el Tiempo)</h3>
                        <ul class="list-disc ml-5 space-y-1 text-gray-700">
                            <li>**Horas:** <span class="font-medium">at 7:30 pm</span>, at noon.</li>
                            <li>**Momentos Específicos:** <span class="font-medium">at midnight</span>, at sunrise.</li>
                            <li>**Días Festivos (sin "Day"):** <span class="font-medium">at Christmas</span>, at Easter.</li>
                            <li>**Expresiones:** <span class="font-medium">at the moment</span>, at the weekend.</li>
                        </ul>
                    </div>

                    <!-- SINCE & FOR -->
                    <div class="bg-gray-100 p-4 rounded-lg shadow-md">
                        <h3 class="text-xl font-bold text-gray-800 mb-2">SINCE & FOR (Duración)</h3>
                        <ul class="list-disc ml-5 space-y-1 text-gray-700">
                            <li>**FOR (Duración):** <span class="font-medium">for three hours</span>, for many years. (Responde a: ¿Por cuánto tiempo?)</li>
                            <li>**SINCE (Punto de Inicio):** <span class="font-medium">since 2010</span>, since last Tuesday. (Responde a: ¿Desde cuándo?)</li>
                        </ul>
                    </div>
                </div>
                <div class="mt-6 p-4 bg-yellow-100 border-l-4 border-yellow-500 text-yellow-800 rounded-lg">
                    💡 **¡Recuerda!** Piensa en un embudo: **IN** es grande (siglos/años) &rarr; **ON** es mediano (días/fechas) &rarr; **AT** es pequeño (horas exactas).
                </div>
            </section>

            <!-- Pestaña 2: Juego de Emparejamiento (Match) -->
            <section id="tab-match" class="tab-content hidden">
                <h2 class="text-2xl font-bold text-secondary mb-4 border-b pb-2">Juego 1: ¡Arrastra y Empareja!</h2>
                <p class="mb-4 text-gray-600">Arrastra la preposición a la casilla de tiempo correcta. ¡Buena suerte!</p>

                <div class="flex flex-wrap justify-center gap-4 mb-8" id="match-draggables">
                    <!-- Las preposiciones se generarán aquí con JS -->
                </div>

                <div id="match-dropzones" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
                    <!-- Las casillas de tiempo se generarán aquí con JS -->
                </div>

                <div class="flex justify-center mt-8">
                    <button onclick="checkMatchGame()" class="bg-accent text-white py-3 px-8 rounded-full font-bold text-lg hover:bg-green-600 transition duration-300 shadow-lg">
                        Verificar Respuestas
                    </button>
                    <button onclick="resetMatchGame()" class="bg-gray-300 text-gray-800 py-3 px-6 rounded-full font-bold text-lg hover:bg-gray-400 transition duration-300 ml-4">
                        Reiniciar
                    </button>
                </div>
                <div id="match-feedback" class="mt-4 text-center font-semibold text-xl"></div>
            </section>

            <!-- Pestaña 3: Juego de Trivia (Quiz) -->
            <section id="tab-quiz" class="tab-content hidden">
                <h2 class="text-2xl font-bold text-accent mb-4 border-b pb-2">Juego 2: ¡Pon a Prueba tu Cerebro!</h2>
                <p class="mb-6 text-gray-600">Selecciona la preposición correcta para cada frase.</p>

                <div id="quiz-container" class="space-y-6">
                    <!-- Las preguntas se generarán aquí con JS -->
                </div>

                <div class="flex justify-center mt-8">
                    <button onclick="checkQuiz()" class="bg-primary text-white py-3 px-8 rounded-full font-bold text-lg hover:bg-indigo-600 transition duration-300 shadow-lg">
                        Finalizar Trivia
                    </button>
                </div>
                <div id="quiz-results" class="mt-4 p-4 bg-gray-100 rounded-lg hidden">
                    <h3 class="text-xl font-bold text-center mb-2">Tu Puntuación: <span id="quiz-score" class="text-secondary">0/0</span></h3>
                    <p id="quiz-summary" class="text-center text-gray-700"></p>
                </div>
            </section>

        </main>
    </div>

    <!-- Modal de Feedback (Simulación de alert()) -->
    <div id="feedback-modal" class="fixed inset-0 bg-gray-900 bg-opacity-75 flex items-center justify-center p-4 z-50 feedback-modal opacity-0 pointer-events-none" aria-modal="true" role="dialog">
        <div class="bg-white rounded-xl p-6 w-full max-w-sm shadow-2xl transform scale-95 transition-transform duration-300" id="modal-content-container">
            <div class="flex justify-between items-center border-b pb-3 mb-4">
                <h3 class="text-2xl font-bold text-primary" id="modal-title">¡Resultado!</h3>
                <button onclick="closeModal()" class="text-gray-400 hover:text-gray-600 text-3xl leading-none">&times;</button>
            </div>
            <p id="modal-message" class="text-lg text-gray-700 mb-6">Mensaje de prueba.</p>
            <div class="flex justify-end">
                <button onclick="closeModal()" class="bg-primary text-white py-2 px-6 rounded-full font-semibold hover:bg-indigo-600">Entendido</button>
            </div>
        </div>
    </div>


    <!-- Lógica JavaScript -->
    <script>
        // --- FUNCIONALIDAD DE PESTAÑAS (TABS) ---
        function showTab(tabName) {
            // Oculta todos los contenidos de las pestañas
            document.querySelectorAll('.tab-content').forEach(tab => {
                tab.classList.add('hidden');
            });

            // Desactiva todos los botones de pestaña
            document.querySelectorAll('.tab-button').forEach(btn => {
                btn.classList.remove('active');
                btn.style.borderBottom = ''; // Elimina el estilo directo
                btn.classList.remove('bg-white'); // Asegura que no tenga fondo blanco (estilo activo)
            });

            // Muestra el contenido de la pestaña seleccionada
            document.getElementById(`tab-${tabName}`).classList.remove('hidden');

            // Activa el botón de la pestaña seleccionada
            const activeBtn = document.getElementById(`tab-btn-${tabName}`);
            activeBtn.classList.add('active');
            activeBtn.classList.add('bg-white'); // Añade fondo blanco para el efecto visual de la pestaña
        }

        // --- FUNCIONALIDAD DEL MODAL ---
        const modal = document.getElementById('feedback-modal');
        const modalMessage = document.getElementById('modal-message');
        const modalTitle = document.getElementById('modal-title');
        const modalContainer = document.getElementById('modal-content-container');

        function showModal(title, message, isSuccess = true) {
            modalTitle.textContent = title;
            modalMessage.innerHTML = message;
            
            // Estilo dinámico del modal
            if (isSuccess) {
                modalTitle.classList.remove('text-secondary');
                modalTitle.classList.add('text-primary');
                modalContainer.querySelector('button').classList.remove('bg-secondary', 'hover:bg-red-600');
                modalContainer.querySelector('button').classList.add('bg-primary', 'hover:bg-indigo-600');
            } else {
                modalTitle.classList.remove('text-primary');
                modalTitle.classList.add('text-secondary');
                modalContainer.querySelector('button').classList.remove('bg-primary', 'hover:bg-indigo-600');
                modalContainer.querySelector('button').classList.add('bg-secondary', 'hover:bg-red-600');
            }

            modal.classList.remove('opacity-0', 'pointer-events-none');
            modalContainer.classList.remove('scale-95');
            modalContainer.classList.add('scale-100');
        }

        function closeModal() {
            modal.classList.add('opacity-0', 'pointer-events-none');
            modalContainer.classList.remove('scale-100');
            modalContainer.classList.add('scale-95');
        }

        // --- JUEGO 1: EMPAREJAMIENTO (DRAG AND DROP) ---

        const matchData = [
            { id: 1, preposition: 'AT', phrase: '7 o’clock', correct: 'AT', group: 'time' },
            { id: 2, preposition: 'ON', phrase: 'Sunday', correct: 'ON', group: 'day' },
            { id: 3, preposition: 'IN', phrase: 'July', correct: 'IN', group: 'month' },
            { id: 4, preposition: 'SINCE', phrase: '2020', correct: 'SINCE', group: 'start' },
            { id: 5, preposition: 'FOR', phrase: 'two weeks', correct: 'FOR', group: 'duration' },
            { id: 6, preposition: 'IN', phrase: 'the morning', correct: 'IN', group: 'part_of_day' },
            { id: 7, preposition: 'ON', phrase: 'October 31st', correct: 'ON', group: 'date' },
            { id: 8, preposition: 'AT', phrase: 'midnight', correct: 'AT', group: 'moment' },
        ];

        let currentMatches = {}; // Para rastrear qué preposición está en qué dropzone

        function generateMatchElements() {
            const draggablesContainer = document.getElementById('match-draggables');
            const dropzonesContainer = document.getElementById('match-dropzones');
            draggablesContainer.innerHTML = '';
            dropzonesContainer.innerHTML = '';
            currentMatches = {};

            // 1. Generar Preposiciones Arrastrables (Draggables)
            // Shuffle the prepositions to make the game different each time
            const prepositions = [...new Set(matchData.map(item => item.preposition))].sort(() => Math.random() - 0.5);

            prepositions.forEach((prep, index) => {
                const prepElement = document.createElement('div');
                prepElement.id = `drag-${prep}-${index}`;
                prepElement.className = 'draggable bg-primary text-white p-3 rounded-lg shadow-md font-bold text-lg min-w-[5rem] text-center';
                prepElement.textContent = prep;
                prepElement.setAttribute('draggable', true);
                prepElement.dataset.preposition = prep;
                prepElement.addEventListener('dragstart', handleDragStart);
                draggablesContainer.appendChild(prepElement);
            });

            // 2. Generar Casillas de Tiempo (Dropzones)
            // Shuffle the dropzones
            const shuffledMatchData = matchData.sort(() => Math.random() - 0.5);

            shuffledMatchData.forEach(item => {
                const dropzoneWrapper = document.createElement('div');
                dropzoneWrapper.className = 'flex flex-col space-y-2';
                dropzoneWrapper.dataset.correctPrep = item.correct;
                dropzoneWrapper.id = `dropzone-${item.id}`;

                const phraseElement = document.createElement('p');
                phraseElement.className = 'text-base font-medium text-gray-800 bg-gray-200 p-2 rounded-lg';
                phraseElement.innerHTML = `... ${item.phrase}`;

                const dropzoneElement = document.createElement('div');
                dropzoneElement.className = 'dropzone';
                dropzoneElement.dataset.id = item.id;
                dropzoneElement.addEventListener('dragover', handleDragOver);
                dropzoneElement.addEventListener('dragleave', handleDragLeave);
                dropzoneElement.addEventListener('drop', handleDrop);

                dropzoneWrapper.appendChild(phraseElement);
                dropzoneWrapper.appendChild(dropzoneElement);
                dropzonesContainer.appendChild(dropzoneWrapper);
            });
            document.getElementById('match-feedback').textContent = '';
        }

        // Event Listeners para Drag and Drop
        let draggedElement = null;

        function handleDragStart(e) {
            draggedElement = e.target;
            e.dataTransfer.setData('text/plain', e.target.dataset.preposition);
            setTimeout(() => e.target.classList.add('opacity-50'), 0);
        }

        function handleDragOver(e) {
            e.preventDefault(); // Permite que el drop ocurra
            e.currentTarget.classList.add('drag-over');
        }

        function handleDragLeave(e) {
            e.currentTarget.classList.remove('drag-over');
        }

        function handleDrop(e) {
            e.preventDefault();
            e.currentTarget.classList.remove('drag-over');

            const dropzone = e.currentTarget;
            const preposition = draggedElement.dataset.preposition;
            const dropzoneId = dropzone.dataset.id;

            // 1. Limpiar la casilla si ya tiene una preposición
            if (dropzone.children.length > 0) {
                // Mueve la preposición actual de vuelta al contenedor de arrastrables
                const currentPrep = dropzone.children[0];
                document.getElementById('match-draggables').appendChild(currentPrep);
                delete currentMatches[dropzoneId];
            }

            // 2. Limpiar el origen de la preposición si estaba en otra casilla
            for (const id in currentMatches) {
                if (currentMatches[id] === preposition) {
                    delete currentMatches[id];
                    break;
                }
            }

            // 3. Mover la preposición al dropzone
            dropzone.appendChild(draggedElement);
            draggedElement.classList.remove('opacity-50');
            
            // 4. Registrar la nueva posición
            currentMatches[dropzoneId] = preposition;
        }

        function checkMatchGame() {
            let correctCount = 0;
            const dropzones = document.querySelectorAll('#match-dropzones > div');
            
            dropzones.forEach(wrapper => {
                const dropzone = wrapper.querySelector('.dropzone');
                const correctPrep = wrapper.dataset.correctPrep;
                const dropzoneId = dropzone.dataset.id;
                const placedPrep = currentMatches[dropzoneId];
                
                // Limpiar estilos anteriores
                wrapper.classList.remove('bg-red-100', 'bg-green-100');

                if (placedPrep) {
                    if (placedPrep === correctPrep) {
                        correctCount++;
                        wrapper.classList.add('bg-green-100');
                    } else {
                        wrapper.classList.add('bg-red-100');
                    }
                } else {
                    wrapper.classList.add('bg-red-100'); // Marcar como incorrecto si está vacío
                }
            });

            const feedback = document.getElementById('match-feedback');
            const totalItems = dropzones.length;
            const message = `¡Tienes ${correctCount} de ${totalItems} correctas!`;
            
            feedback.textContent = message;
            feedback.classList.remove('text-red-600', 'text-green-600');
            feedback.classList.add(correctCount === totalItems ? 'text-green-600' : 'text-red-600');

            if (correctCount === totalItems) {
                showModal('¡Felicidades!', '¡Has emparejado todas las preposiciones correctamente! Eres un Maestro del Tiempo.', true);
            } else {
                 showModal('Sigue Intentando', `Aún te faltan ${totalItems - correctCount} preposiciones. Revisa tus respuestas marcadas en rojo.`, false);
            }
        }

        function resetMatchGame() {
            generateMatchElements(); // Regenera todos los elementos
            document.getElementById('match-feedback').textContent = '';
            document.querySelectorAll('#match-dropzones > div').forEach(wrapper => {
                wrapper.classList.remove('bg-red-100', 'bg-green-100');
            });
            showModal('Juego Reiniciado', 'Los elementos de arrastre y las casillas se han mezclado. ¡Empieza de nuevo!', true);
        }

        // --- JUEGO 2: TRIVIA (QUIZ) ---

        const quizQuestions = [
            {
                question: "We usually have dinner ___ 7:00 PM.",
                options: ["in", "on", "at"],
                answer: "at"
            },
            {
                question: "My birthday is ___ September 25th.",
                options: ["in", "on", "at"],
                answer: "on"
            },
            {
                question: "She has been studying English ___ ten years.",
                options: ["since", "for", "in"],
                answer: "for"
            },
            {
                question: "The Roman Empire fell ___ the 5th century.",
                options: ["at", "in", "on"],
                answer: "in"
            },
            {
                question: "I haven't seen him ___ last Christmas.",
                options: ["since", "for", "at"],
                answer: "since"
            },
            {
                question: "Do you prefer to travel ___ winter?",
                options: ["on", "at", "in"],
                answer: "in"
            },
            {
                question: "Let's meet ___ Friday morning.",
                options: ["at", "on", "in"],
                answer: "on"
            },
            {
                question: "The plane will land ___ noon.",
                options: ["in", "on", "at"],
                answer: "at"
            }
        ];

        function generateQuiz() {
            const container = document.getElementById('quiz-container');
            container.innerHTML = '';
            document.getElementById('quiz-results').classList.add('hidden');

            quizQuestions.forEach((q, index) => {
                const questionElement = document.createElement('div');
                questionElement.className = 'bg-white p-5 rounded-xl shadow-lg border border-gray-200';
                questionElement.innerHTML = `
                    <p class="text-lg font-semibold mb-3 text-gray-800">${index + 1}. ${q.question.replace('___', '<span class="text-secondary font-extrabold">___</span>')}</p>
                    <div class="flex flex-col space-y-2 sm:flex-row sm:space-y-0 sm:space-x-4" data-answer="${q.answer}">
                        ${q.options.map(option => `
                            <button 
                                class="quiz-option bg-gray-100 text-gray-800 py-2 px-4 rounded-full font-medium hover:bg-gray-200 transition duration-150 border border-gray-300"
                                onclick="selectOption(this, ${index})"
                                data-value="${option}"
                            >
                                ${option.toUpperCase()}
                            </button>
                        `).join('')}
                    </div>
                    <div class="feedback-msg mt-3 font-medium hidden"></div>
                `;
                container.appendChild(questionElement);
            });
        }

        function selectOption(button, questionIndex) {
            const container = button.closest('div');
            const allOptions = container.querySelectorAll('.quiz-option');
            
            // Remover estilos de selección previos y feedback
            allOptions.forEach(opt => {
                opt.classList.remove('bg-primary', 'bg-accent', 'bg-secondary', 'text-white', 'border-4', 'border-primary', 'border-accent', 'border-secondary');
                opt.classList.add('bg-gray-100', 'text-gray-800', 'border-gray-300');
            });
            container.querySelector('.feedback-msg').classList.add('hidden');

            // Aplicar estilo de selección
            button.classList.remove('bg-gray-100', 'text-gray-800');
            button.classList.add('bg-primary', 'text-white');
            
            // Guardar la selección (simulando un input de radio)
            container.dataset.selected = button.dataset.value;
        }

        function checkQuiz() {
            let score = 0;
            const totalQuestions = quizQuestions.length;
            const containers = document.querySelectorAll('#quiz-container > div');

            containers.forEach(container => {
                const optionsDiv = container.querySelector('[data-answer]');
                const correctAnswer = optionsDiv.dataset.answer;
                const selectedAnswer = optionsDiv.dataset.selected;
                const feedbackMsg = container.querySelector('.feedback-msg');
                const allOptions = optionsDiv.querySelectorAll('.quiz-option');

                // Mostrar el feedback de la respuesta
                feedbackMsg.classList.remove('hidden');
                feedbackMsg.classList.remove('text-green-600', 'text-red-600');
                
                // Limpiar estilos de los botones
                allOptions.forEach(opt => {
                    opt.classList.remove('bg-primary', 'text-white', 'border-4', 'border-red-500', 'border-green-500');
                });

                if (selectedAnswer) {
                    if (selectedAnswer === correctAnswer) {
                        score++;
                        feedbackMsg.textContent = '¡Correcto!';
                        feedbackMsg.classList.add('text-green-600');
                        // Marcar la opción correcta
                        allOptions.forEach(opt => {
                             if (opt.dataset.value === correctAnswer) {
                                opt.classList.remove('bg-gray-100', 'text-gray-800');
                                opt.classList.add('bg-accent', 'text-white', 'border-4', 'border-green-500');
                            }
                        });

                    } else {
                        feedbackMsg.textContent = `Incorrecto. La respuesta correcta es "${correctAnswer.toUpperCase()}".`;
                        feedbackMsg.classList.add('text-red-600');
                        // Marcar la incorrecta seleccionada y la correcta
                         allOptions.forEach(opt => {
                             if (opt.dataset.value === selectedAnswer) {
                                opt.classList.remove('bg-primary', 'text-white');
                                opt.classList.add('bg-secondary', 'text-white', 'border-4', 'border-red-500');
                            }
                            if (opt.dataset.value === correctAnswer) {
                                opt.classList.remove('bg-gray-100', 'text-gray-800');
                                opt.classList.add('bg-accent', 'text-white', 'border-4', 'border-green-500');
                            }
                        });
                    }
                } else {
                    feedbackMsg.textContent = `No respondiste. La respuesta correcta es "${correctAnswer.toUpperCase()}".`;
                    feedbackMsg.classList.add('text-red-600');
                     // Marcar la correcta
                     allOptions.forEach(opt => {
                        if (opt.dataset.value === correctAnswer) {
                            opt.classList.remove('bg-gray-100', 'text-gray-800');
                            opt.classList.add('bg-accent', 'text-white', 'border-4', 'border-green-500');
                        }
                    });
                }
            });

            // Actualizar el resumen de resultados
            document.getElementById('quiz-score').textContent = `${score}/${totalQuestions}`;
            const summaryText = document.getElementById('quiz-summary');
            document.getElementById('quiz-results').classList.remove('hidden');

            let finalMessage = '';
            if (score === totalQuestions) {
                finalMessage = '¡Felicidades! Tienes un dominio excelente de todas las preposiciones.';
            } else if (score >= totalQuestions / 2) {
                finalMessage = '¡Buen trabajo! Estás muy cerca de la perfección. Revisa las respuestas incorrectas.';
            } else {
                finalMessage = 'Sigue practicando. Te recomiendo volver a la pestaña de "Reglas" para repasar IN, ON y AT.';
            }
            summaryText.textContent = finalMessage;
            
            showModal('Trivia Finalizada', `Obtuviste ${score} de ${totalQuestions} respuestas correctas. ${finalMessage}`, score === totalQuestions);
        }

        // Inicialización al cargar la página
        window.onload = function() {
            // Generar el contenido de los juegos
            generateMatchElements();
            generateQuiz();

            // Asegurar que la pestaña de Reglas esté activa al inicio
            showTab('rules'); 
        };
    </script>
</body>
</html>
