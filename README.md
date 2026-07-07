_G.PararFarm = false

local Players = game:GetService("Players")
local VirtualInputManager = game:GetService("VirtualInputManager")
local Camera = workspace.CurrentCamera
local Player = Players.LocalPlayer

-- ====================================================================
-- CIRCUITO COMPLETO MAPEADO (SEM TRAVAMENTOS COORDENADOS)
-- ====================================================================
local Coordenadas = {
    Praia               = Vector3.new(-166.83, 251.99, 712.95),
    EntradaDoBeco       = Vector3.new(-191.16, 254.94, 542.16),
    SaidaDoBeco         = Vector3.new(-193.25, 254.94, 477.94),
    CalcadaRestaurante  = Vector3.new(-305.02, 254.95, 455.70),
    PortaDoRestaurante  = Vector3.new(-275.39, 256.20, 423.58),
    CorredorInterno     = Vector3.new(-273.75, 256.12, 378.21), -- Rota direta corrigida
    PontoDeVenda        = Vector3.new(-253.49, 256.20, 379.81)
}

-- Tempo de espera pescando na praia (Mude para 35 segundos quando for deixar AFK)
local TempoEsperaNaPraia = 2 

-- Funções de controle do Shift (Corrida)
local function AtivarCorrida()
    VirtualInputManager:SendKeyEvent(true, Enum.KeyCode.LeftShift, false, game)
end

local function DesativarCorrida()
    VirtualInputManager:SendKeyEvent(false, Enum.KeyCode.LeftShift, false, game)
end

-- Função de movimentação estável com sistema anti-travamento integrado
local function MoverGarantido(nomeDoPonto, destino)
    local char = Player.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")
    local humanoid = char and char:FindFirstChildOfClass("Humanoid")
    if not root or not humanoid then return end
    
    local destinoAjustado = Vector3.new(destino.X, root.Position.Y, destino.Z)
    
    print(">> Indo para: " .. nomeDoPonto)
    humanoid:MoveTo(destinoAjustado)
    task.spawn(AtivarCorrida)
    
    local chegou = false
    local conexao
    
    conexao = humanoid.MoveToFinished:Connect(function(reached)
        chegou = true
        conexao:Disconnect()
    end)
    
    local tempoInicial = os.clock()
    repeat 
        task.wait(0.05)
        if root.AssemblyLinearVelocity.Magnitude < 1 then
            humanoid.Jump = true
        end
    until chegou or (os.clock() - tempoInicial > 12)
    
    if conexao.Connected then
        conexao:Disconnect()
    end
    
    DesativarCorrida()
end

-- ====================================================================
-- FUNÇÃO DE VENDA FUNCIONAL (CLIQUE POR PROPORÇÃO DA TELA)
-- ====================================================================
local function ExecutarVendaPorProporcao()
    pcall(function()
        -- Obtém as dimensões atuais da janela do jogo
        local screenSize = Camera.ViewportSize
        local screenX = screenSize.X
        local screenY = screenSize.Y
        
        -- Calcula o ponto central inferior do botão vermelho
        local cliqueX = screenX * 0.50
        local cliqueY = screenY * 0.86
        
        print(">> [Venda] Posicionando clique em X: " .. math.floor(cliqueX) .. " Y: " .. math.floor(cliqueY))
        print(">> Segurando botão por 5.5 segundos...")
        
        -- Clica e segura o botão esquerdo do mouse
        VirtualInputManager:SendMouseButtonEvent(cliqueX, cliqueY, 0, true, game, 1)
        
        -- Tempo estendido para preencher toda a barra com segurança
        task.wait(5.5)
        
        -- Solta o clique do mouse
        VirtualInputManager:SendMouseButtonEvent(cliqueX, cliqueY, 0, false, game, 1)
        
        print(">> [Sucesso] Processo de venda concluído.")
    end)
end

-- ====================================================================
-- LOOP PRINCIPAL DO SCRIPT UNIFICADO
-- ====================================================================
print("=== FARM COMPLETO UNIFICADO E INTEGRADO INICIADO ===")

while not _G.PararFarm do
    print("Aguardando peixes na praia...")
    task.wait(TempoEsperaNaPraia)
    
    -- ==================== ROTA DE IDA ====================
    MoverGarantido("Entrada do Beco", Coordenadas.EntradaDoBeco)
    task.wait(0.1)
    
    MoverGarantido("Saída do Beco", Coordenadas.SaidaDoBeco)
    task.wait(0.1)
    
    MoverGarantido("Calçada externa", Coordenadas.CalcadaRestaurante)
    task.wait(0.1)
    
    MoverGarantido("Alinhando na Porta", Coordenadas.PortaDoRestaurante)
    task.wait(0.1)
    
    MoverGarantido("Corredor Interno", Coordenadas.CorredorInterno)
    task.wait(0.1)
    
    MoverGarantido("Ponto de Venda Final", Coordenadas.PontoDeVenda)
    
    -- ==================== EXECUÇÃO DA VENDA ====================
    print("Abrindo interface de vendas...")
    task.wait(1.5)
    ExecutarVendaPorProporcao()
    task.wait(1.0)
    
    -- ==================== ROTA DE RETORNO ====================
    MoverGarantido("Voltando pelo Corredor", Coordenadas.CorredorInterno)
    task.wait(0.1)

    MoverGarantido("Saindo pela Porta", Coordenadas.PortaDoRestaurante)
    task.wait(0.1)
    
    MoverGarantido("Retornando para a Calçada", Coordenadas.CalcadaRestaurante)
    task.wait(0.1)
    
    MoverGarantido("Saída do Beco (Retorno)", Coordenadas.SaidaDoBeco)
    task.wait(0.1)
    
    MoverGarantido("Entrada do Beco (Retorno)", Coordenadas.EntradaDoBeco)
    task.wait(0.1)
    
    MoverGarantido("Praia (Ponto Inicial)", Coordenadas.Praia)
end
