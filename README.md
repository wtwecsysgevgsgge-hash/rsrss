-- ServerScriptService
while true do
    wait(5)
    for _, player in pairs(game.Players:GetPlayers()) do
        local stats = player:FindFirstChild("leaderstats")
        if stats and stats.Coins.Value >= 100 then
            stats.Coins.Value -= 100
            print(player.Name .. " comprou automaticamente")
        end
    end
end
while true do
    wait(10)
    for _, player in pairs(game.Players:GetPlayers()) do
        local stats = player:FindFirstChild("leaderstats")
        if stats and stats.Level.Value >= 100 then
            stats.Level.Value = 0
            stats.Rebirths.Value += 1
            print(player.Name .. " fez rebirth automático")
        end
    end
end
game.Players.PlayerAdded:Connect(function(player)
    player.Idled:Connect(function()
        game:GetService("VirtualUser"):Button2Down(Vector2.new(0,0),workspace.CurrentCamera.CFrame)
        wait(1)
        game:GetService("VirtualUser"):Button2Up(Vector2.new(0,0),workspace.CurrentCamera.CFrame)
    end)
end)
