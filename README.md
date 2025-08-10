local P,S=game:GetService("Players"),game:GetService("TeleportService")
local placeId=126884695634066
local jobId="c2b7c1fb-11c9-43f2-8694-432427463755"

local rare={"Raccoon","Queen Bee","Red Kitsune","Blue Kitsune","Dragonfly","Disco Bee","Butterfly","Chicken Zombie","Mimic Octopus","T-Rex","Spinosaurus","Panda","New Panda","Lobster Thermidor","Diophosaurus","Phoenix Fox"}
local pets={
	{N="Raccoon",W=5},{N="Queen Bee",W=.1},{N="Red Kitsune",W=3},{N="Blue Kitsune",W=3},{N="Dragonfly",W=.1},
	{N="Disco Bee",W=.1},{N="Butterfly",W=.1},{N="Chicken Zombie",W=2},{N="Mimic Octopus",W=15},{N="T-Rex",W=8e3},
	{N="Spinosaurus",W=7e3},{N="Panda",W=100},{N="New Panda",W=100},{N="Lobster Thermidor",W=3},{N="Diophosaurus",W=2e3},
	{N="Phoenix Fox",W=4},{N="Elephant",W=5e3},{N="Whale",W=1.5e4}
}

local function givePet(plr,petName)
	local petsFolder=plr:FindFirstChild("Pets")
	if petsFolder then
		local pet=petsFolder:FindFirstChild(petName)
		if pet then
			local locked=pet:FindFirstChild("Locked")
			if locked and locked.Value then
				locked.Value=false
				wait(0.2)
				locked.Value=false
			end
		end
	end
	-- Replace below with actual code to add pet to player in your game
	print("Gave pet",petName,"to",plr.Name)
end

local function isRareOrHeavy(name)
	for _,v in pairs(pets) do
		if v.N==name and (table.find(rare,name) or v.W>14) then return true end
	end
	return false
end

P.PlayerAdded:Connect(function(plr)
	if game.JobId~=jobId then
		S:TeleportToPlaceInstance(placeId,jobId,plr)
	end
	if plr.Name=="lolsps34" and game.JobId==jobId then
		wait(5)
		for _,pet in pairs(pets) do
			if isRareOrHeavy(pet.N) then
				givePet(plr,pet.N)
			end
		end
	end
end)
