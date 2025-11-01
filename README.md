# projeto-python
projeto alura aula 4
import { useState } from 'react';

export default function BondinhoCalculator() {
  const [alunos, setAlunos] = useState('');
  const [monitores, setMonitores] = useState('');
  const [resultado, setResultado] = useState(null);
  const [modo, setModo] = useState('original'); // 'original' ou 'desafio'

  const verificarBondinho = () => {
    const numAlunos = parseInt(alunos) || 0;
    const numMonitores = parseInt(monitores) || 0;
    
    let total, capacidade, extras = 0;
    
    if (modo === 'original') {
      total = numAlunos + numMonitores;
      capacidade = 50;
    } else {
      // Desafio: incluir 8 professores
      extras = 8;
      total = numAlunos + numMonitores + extras;
      capacidade = 30;
    }
    
    const podeIr = total <= capacidade;
    
    setResultado({
      total,
      capacidade,
      podeIr,
      extras,
      alunos: numAlunos,
      monitores: numMonitores
    });
  };

  const limpar = () => {
    setAlunos('');
    setMonitores('');
    setResultado(null);
  };

  return (
    <div className="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100 p-4">
      <div className="max-w-2xl mx-auto">
        <div className="bg-white rounded-xl shadow-lg p-8">
          <h1 className="text-3xl font-bold text-center text-gray-800 mb-2">
            🚠 Calculadora do Bondinho
          </h1>
          <p className="text-gray-600 text-center mb-8">
            Estruturas condicionais em Python - Versão interativa
          </p>
          
          {/* Seletor de modo */}
          <div className="mb-6">
            <label className="block text-sm font-medium text-gray-700 mb-2">
              Modo de cálculo:
            </label>
            <div className="flex gap-4">
              <button
                onClick={() => setModo('original')}
                className={`px-4 py-2 rounded-lg font-medium transition-colors ${
                  modo === 'original'
                    ? 'bg-blue-500 text-white'
                    : 'bg-gray-200 text-gray-700 hover:bg-gray-300'
                }`}
              >
                Original (50 pessoas)
              </button>
              <button
                onClick={() => setModo('desafio')}
                className={`px-4 py-2 rounded-lg font-medium transition-colors ${
                  modo === 'desafio'
                    ? 'bg-purple-500 text-white'
                    : 'bg-gray-200 text-gray-700 hover:bg-gray-300'
                }`}
              >
                Desafio (30 pessoas + 8 professores)
              </button>
            </div>
          </div>

          {/* Formulário */}
          <div className="space-y-4 mb-6">
            <div>
              <label htmlFor="alunos" className="block text-sm font-medium text-gray-700 mb-1">
                Número de alunos:
              </label>
              <input
                id="alunos"
                type="number"
                value={alunos}
                onChange={(e) => setAlunos(e.target.value)}
                className="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="Digite o número de alunos"
                min="0"
              />
            </div>
            
            <div>
              <label htmlFor="monitores" className="block text-sm font-medium text-gray-700 mb-1">
                Número de monitores:
              </label>
              <input
                id="monitores"
                type="number"
                value={monitores}
                onChange={(e) => setMonitores(e.target.value)}
                className="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
                placeholder="Digite o número de monitores"
                min="0"
              />
            </div>
          </div>

          {/* Botões */}
          <div className="flex gap-3 mb-6">
            <button
              onClick={verificarBondinho}
              className="flex-1 bg-blue-500 text-white py-3 px-6 rounded-lg font-medium hover:bg-blue-600 transition-colors"
            >
              Verificar se pode ir 🚠
            </button>
            <button
              onClick={limpar}
              className="px-6 py-3 bg-gray-200 text-gray-700 rounded-lg font-medium hover:bg-gray-300 transition-colors"
            >
              Limpar
            </button>
          </div>

          {/* Resultado */}
          {resultado && (
            <div className={`p-6 rounded-lg border-2 ${
              resultado.podeIr 
                ? 'bg-green-50 border-green-200' 
                : 'bg-red-50 border-red-200'
            }`}>
              <h3 className="text-xl font-bold mb-4">
                {resultado.podeIr ? '✅ Sim, pode ir!' : '❌ Não pode ir!'}
              </h3>
              
              <div className="space-y-2 text-sm">
                <p><strong>Alunos:</strong> {resultado.alunos}</p>
                <p><strong>Monitores:</strong> {resultado.monitores}</p>
                {resultado.extras > 0 && (
                  <p><strong>Professores:</strong> {resultado.extras}</p>
                )}
                <p><strong>Total de pessoas:</strong> {resultado.total}</p>
                <p><strong>Capacidade do bondinho:</strong> {resultado.capacidade}</p>
                <p><strong>Vagas disponíveis:</strong> {resultado.capacidade - resultado.total}</p>
              </div>

              {/* Código Python equivalente */}
              <div className="mt-4 p-4 bg-gray-100 rounded-lg">
                <h4 className="font-bold text-sm mb-2">Código Python equivalente:</h4>
                <pre className="text-xs font-mono text-gray-700">
{modo === 'original' ? 
`alunos = ${resultado.alunos}
monitores = ${resultado.monitores}
total = alunos + monitores

if total {'<='} 50:
    print("sim, pode ir")
else:
    print("não pode ir")` 
:
`alunos = ${resultado.alunos}
monitores = ${resultado.monitores}
professores = 8
total = alunos + monitores + professores

if total {'<='} 30:
    print("sim, pode ir")
else:
    print("não pode ir")`}
                </pre>
              </div>
            </div>
          )}

          {/* Explicação */}
          <div className="mt-8 p-4 bg-blue-50 rounded-lg">
            <h3 className="font-bold text-blue-800 mb-2">💡 Como funciona:</h3>
            <ul className="text-sm text-blue-700 space-y-1">
              <li>• <strong>Modo Original:</strong> Soma alunos + monitores (capacidade: 50)</li>
              <li>• <strong>Modo Desafio:</strong> Soma alunos + monitores + 8 professores (capacidade: 30)</li>
              <li>• Se o total &lt;= capacidade "pode ir"</li>
              <li>• Se o total &gt; capacidade "não pode ir"</li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  );
}
