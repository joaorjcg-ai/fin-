<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>React Playground</title>
    <script src="https://unpkg.com/react@17/umd/react.production.min.js"></script>
    <script src="https://unpkg.com/react-dom@17/umd/react-dom.production.min.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script src="https://unpkg.com/prop-types@15.7.2/prop-types.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/recharts@2.5.0/umd/Recharts.min.js"></script>
    <script src="https://unpkg.com/@material-ui/core@4.12.4/umd/material-ui.development.js"></script>
    <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    <style>
        #error-container {
            color: orange;
            font-size: 16px;
            margin: 12px;
            min-height: 120px;
            overflow-y: auto;
            border: 1px solid orange;
            padding: 10px;
            border-radius: 8px;
            background-color: #ff96000d;
            display: none;
        }
    </style>
</head>
<body>
    <div id="artifact_react"></div>
    <div id="error-container"></div>
    <script type="text/babel">
        try {
            const { useState } = React;

            function App() {
                const [aporteMensal, setAporteMensal] = useState(100);
                const [dividendoAnualDesejado, setDividendoAnualDesejado] = useState(1500);
                const [rendimentoMedioDividendos, setRendimentoMedioDividendos] = useState(4.9);
                const [taxaCrescimentoCapitalAnual, setTaxaCrescimentoCapitalAnual] = useState(7);
                const [resultadoAnos, setResultadoAnos] = useState(null);

                const calcularTempoParaDividendos = () => {
                    const rendimentoDecimal = rendimentoMedioDividendos / 100;
                    const crescimentoDecimal = taxaCrescimentoCapitalAnual / 100;

                    if (rendimentoDecimal <= 0) {
                        setResultadoAnos("Rendimento de dividendos deve ser maior que zero.");
                        return;
                    }

                    const capitalNecessario = dividendoAnualDesejado / rendimentoDecimal;

                    let capitalAtual = 0;
                    let anos = 0;

                    while (capitalAtual < capitalNecessario) {
                        anos += 1;
                        capitalAtual += aporteMensal * 12;
                        capitalAtual *= (1 + crescimentoDecimal);

                        if (anos > 200) { // Limite para evitar loops infinitos
                            setResultadoAnos("Demasiado tempo para atingir o objetivo com as premissas atuais.");
                            return;
                        }
                    }
                    setResultadoAnos(anos);
                };

                return (
                    <div className="p-6 max-w-md mx-auto bg-white rounded-xl shadow-md space-y-4">
                        <h2 className="text-2xl font-bold text-center text-gray-800">Calculadora de Dividendos</h2>
                        
                        <div>
                            <label htmlFor="aporteMensal" className="block text-sm font-medium text-gray-700">Aporte Mensal (€)</label>
                            <input
                                type="number"
                                id="aporteMensal"
                                className="mt-1 block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm"
                                value={aporteMensal}
                                onChange={(e) => setAporteMensal(parseFloat(e.target.value))}
                            />
                        </div>

                        <div>
                            <label htmlFor="dividendoAnualDesejado" className="block text-sm font-medium text-gray-700">Dividendo Anual Desejado (€)</label>
                            <input
                                type="number"
                                id="dividendoAnualDesejado"
                                className="mt-1 block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm"
                                value={dividendoAnualDesejado}
                                onChange={(e) => setDividendoAnualDesejado(parseFloat(e.target.value))}
                            />
                        </div>

                        <div>
                            <label htmlFor="rendimentoMedioDividendos" className="block text-sm font-medium text-gray-700">Rendimento Médio de Dividendos (%)</label>
                            <input
                                type="number"
                                id="rendimentoMedioDividendos"
                                className="mt-1 block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm"
                                value={rendimentoMedioDividendos}
                                onChange={(e) => setRendimentoMedioDividendos(parseFloat(e.target.value))}
                            />
                        </div>

                        <div>
                            <label htmlFor="taxaCrescimentoCapitalAnual" className="block text-sm font-medium text-gray-700">Taxa de Crescimento Anual do Capital (%)</label>
                            <input
                                type="number"
                                id="taxaCrescimentoCapitalAnual"
                                className="mt-1 block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm"
                                value={taxaCrescimentoCapitalAnual}
                                onChange={(e) => setTaxaCrescimentoCapitalAnual(parseFloat(e.target.value))}
                            />
                        </div>

                        <button
                            onClick={calcularTempoParaDividendos}
                            className="w-full flex justify-center py-2 px-4 border border-transparent rounded-md shadow-sm text-sm font-medium text-white bg-indigo-600 hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-indigo-500"
                        >
                            Calcular Tempo
                        </button>

                        {resultadoAnos !== null && (
                            <div className="mt-4 p-3 bg-indigo-50 rounded-md text-center">
                                <p className="text-lg font-medium text-indigo-800">
                                    {typeof resultadoAnos === 'number' 
                                        ? `Você levará aproximadamente ${resultadoAnos} anos para atingir seu objetivo.`
                                        : resultadoAnos
                                    }
                                </p>
                            </div>
                        )}
                    </div>
                );
            }
            ReactDOM.render(<App />, document.getElementById('artifact_react'));
        } catch(error) {
            displayError('An error occurred while loading the application.');
        }
        window.addEventListener('error', function(event) {
            displayError(event.message, event.error?.stack);
        });
        function displayError(message, stackInfo) {
            const errorContainer = document.getElementById('error-container');
            const errorMessage = document.createElement('div');
            errorMessage.textContent = message;
            errorContainer.appendChild(errorMessage);
            if(stackInfo) {
                const stackErrorMessage = document.createElement('pre');
                stackErrorMessage.textContent = stackInfo.substring(0, 130);
                errorContainer.appendChild(stackErrorMessage);
            }
            errorContainer.style.display = 'block';
        }
    </script>
</body>
</html>
