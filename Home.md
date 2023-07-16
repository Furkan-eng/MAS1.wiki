% Define the number of zones, generator types, and load types numZones = 3; numGenTypes = 3; % PV, SHP, BESS numLoadTypes = 2; 
 
% Define the initial power generation and demand for each zone and generator/load type 
% These values can be obtained from the power flow calculation stage initialGeneration = zeros(numZones, numGenTypes); initialDemand = zeros(numZones, numLoadTypes); 

% Define the voltage and power limits for each generator type % These values can be obtained from the generator specifications pvVoltageLimits = [0.95 1.05]; % [min max] pvPowerLimits = [0 100]; % [min max] shpVoltageLimits = [0.95 1.05]; % [min max] shpPowerLimits = [0 50]; % [min max] bessVoltageLimits = [0.95 1.05]; % [min max] bessPowerLimits = [-50 50]; % [min max] 
 
% Define the voltage sensitivity coefficients for each load type % These values can be obtained from the load specifications loadVoltageSensitivity = 0.5; 
 
% Initialize the power generation and demand for each zone and generator/load type powerGeneration = initialGeneration; powerDemand = initialDemand; 
% Define the communication structure between the agents 
% Each zone agent communicates with its generator agents and load agents % Each zone agent also communicates with the zone agents of its neighboring zones communicationStructure = {[1 2], [1 3], [2 3]}; % Each cell represents a zone, and the elements represent the neighboring zones 
% Define the sequence of operations for each time step for t = 1:numTimeSteps 
    % Loop over each zone agent 
    for i = 1:numZones 
        % Get the current power generation and demand for the zone         currentGeneration = powerGeneration(i,:);         currentDemand = powerDemand(i,:); 
        % Check if there is a change in the power generation or demand         if checkChange(currentGeneration, currentDemand) 
            % If there is a change, send an inform message to the zone agent             informMessage = createInformMessage(currentGeneration, currentDemand);             zoneAgent(i).receiveInformMessage(informMessage); 
             
            % Get the request message from the zone agent             requestMessage = zoneAgent(i).getRequestMessage(); 
             
            % Loop over each generator agent in the zone             for j = 1:numGenTypes 
                % Check if the generator can handle the change in power demand                 if check Capability (request Message. Power Change(j), currentGeneration(j), pvVoltageLimits, pvPowerLimits, shpVoltageLimits, shpPowerLimits, bessVoltageLimits, bessPowerLimits) 
      % If the generator can handle the change, send an agree message to the zone agent                     agreeMessage = createAgreeMessage(requestMessage.powerChange(j));                     zoneAgent(i).receiveAgreeMessage(agreeMessage); 
                     
                    % Update the power generation for the generator                     currentGeneration(j) = currentGeneration(j) + requestMessage.powerChange(j); 
                else 
 % If the generator cannot handle the change, send a refuse message to the zone agent                     refuseMessage = createRefuseMessage();                     zoneAgent(i).receiveRefuseMessage(refuseMessage); 
                end             end 
             
            % Update the power generation for the zone             powerGeneration(i,:) = currentGeneration; 
% Define the zone agent class classdef ZoneAgent     properties         zone % zone index         demand % demand at each bus in the zone         generation % total generation of all generators in the zone         zonalRDG % list of generator agents in the zone         neighborZones % list of neighboring zone agents     end 
    methods         function obj = ZoneAgent(zone, demand, generation, zonalRDG, neighborZones)             obj.zone = zone;             obj.demand = demand;             obj.generation = generation;             obj.zonalRDG = zonalRDG;             obj.neighborZones = neighborZones; 
        end 
         
        function [agreement, proposal] = adjustPower(obj, demandChange) 
            % Inform ZA of demand change             informMsg = struct('type', 'inform', 'demandChange', demandChange);             agreement = false;             proposal = []; 
        % Request generation change from each RDG             for i = 1:length(obj.zonalRDG)                 generator = obj.zonalRDG(i);                 requestMsg = struct('type', 'request', 'demandChange', demandChange); 
                [response, portion] = generator.adjustPower(requestMsg); 
                 
                % Check if RDG can handle demand change                 if strcmp(response.type, 'agree')                     agreement = true;                     return;                 elseif strcmp(response.type, 'inform')                     proposal = [proposal, struct('agent', generator, 'portion', portion)];                 end             end 
             
            % Request neighboring zones to participate             if isempty(proposal)                 for j = 1:length(obj.neighborZones)                     neighbor = obj.neighborZones(j);                     cfpMsg = struct('type', 'callForProposal', 'demandChange', demandChange, 
'requester', obj);                     proposalMsg = neighbor.processCFP(cfpMsg); 
                     
                    if strcmp(proposalMsg.type, 'proposal')                         proposal = [proposal, struct('agent', neighbor, 'portion', proposalMsg.portion)]; 
                    end                 end 
                 
                % Rank proposals according to nearest neighbors                 proposal = sort(proposal, 'ComparisonFunction', @(a, b) ...                     abs(a.agent.zone - obj.zone) < abs(b.agent.zone - obj.zone)); 
                 
                % Accept proposal from nearest neighbor                 for k = 1:length(proposal)                     neighborProposal = proposal(k);                     responseMsg = neighborProposal.agent.processProposal(proposalMsg);                     if strcmp(responseMsg.type, 'agree')                         agreement = true;                         return;                     elseif strcmp(responseMsg.type, 'inform')                         demandChange = demandChange - responseMsg.portion; 
                    end 
                     
                    if demandChange <= 0 
                        return;                     end                 end             end         end     end end 
 
% Define the generator agent class classdef GeneratorAgent     properties         type % generator type (PV, SHP, BESS)         RDG % RDG index         capacity % maximum capacity of the generator         zone % zone index         outputPower % current output power of the generator     end 
     
    methods         function obj = GeneratorAgent(type, RDG, capacity, zone, outputPower) 
            obj.type = type;             obj.RDG = RDG;             obj.capacity = capacity;             obj.zone = zone;             obj.outputPower = outputPower; 
        end 
         
        function [response, portion] = adjustPower(obj, request)             demandChange = request.demandChange; 
             
            % Check if generator can handle demand change 
% Step 4: Generation agent checks capability to handle change and estimates impact on voltage for i = 1:length(GA)     if GA(i).zone == k         if GA(i).type == "PV" 
            % PV generator - no capability to adjust output power 
            GA(i).reply = "Refuse";             GA(i).deltaP = 0;         elseif GA(i).type == "SHP" 
            % SHP generator - capability to adjust output power 
            deltaP = (deltaL + sum([GA(i).childLoad.deltaL])) / GA(i).eff; 
            % check if within operating limits             if deltaP < GA(i).Pmin || deltaP > GA(i).Pmax 
     GA(i).reply = "Refuse";                 GA(i).deltaP = 0;             else 
                % estimate impact on voltage                 alpha = -GA(i).beta / GA(i).Pmax;                 deltaV = alpha * deltaP;                 V = GA(i).V + deltaV;                 if V < GA(i).Vmin || V > GA(i).Vmax 
                    GA(i).reply = "Inform";                     GA(i).deltaP = 0;                 else 
                    GA(i).reply = "Agree";                     GA(i).deltaP = deltaP;                 end             end 
        elseif GA(i).type == "BESS" 
            % BESS - capability to adjust charging/discharging power     
deltaP = (deltaL + sum([GA(i).childLoad.deltaL])) / GA(i).eff; 
            % check if within operating limits             if deltaP < -GA(i).Pmax || deltaP > GA(i).Pmax 
                GA(i).reply = "Refuse"; 
                GA(i).deltaP = 0; 
            else 
                % estimate impact on voltage                 alpha = -GA(i).beta / GA(i).Pmax;                 deltaV = alpha * deltaP;                 V = 
GA(i).V + deltaV;                 if V < GA(i).Vmin || V > GA(i).Vmax 
                    GA(i).reply = "Inform";                     GA(i).deltaP = 0;                 else 
                    GA(i).reply = "Agree";                     GA(i).deltaP = deltaP;                 end             end         end     end end 
