# staking
## internals
### minting
 ⁃ each year x amount of tokens are minted in total 
 ⁃ each day x/365 tokens are minted and distributed amongst neurons according to their staking power
 ⁃ the share of the tokens minted to a neuron is calculated by the flowers locked in it, in this calculation btc flowere count twice as much as eth or icp flowers
 ⁃ lets imagine there are 100 tokens to be minted for a certain day. there are 2 neurons a and b. a has one of each flowers locked, b has 3 btc flowers. the total staking  power for that day is   2+1+1+6=10. a owns 4 voting power (40%) and b 6 (60%). therefore a received 40 tokens as staking rewards and b 60 tokens
### voting
 ⁃ when calculating the voting power, the fpdao canister has to make a call to the getVotingPower method to include staked flowers when a vote is being cast

## interface
### createNeuron(nonce : nat32) -> Account
 ⁃ creates an account derived from the caller principal and a nonce that is under the control of the canister
 ⁃ the account is returned from the call
### claimNeuron(nonce : nat32) -> Result<NeuronId : nat32, Error : Text>
 ⁃ checks if the account derived from the nonce and the caller principal  holds at least one flower
 ⁃ if so, creates an internal entry in a hashmap using a nat32 as the key and storing information about the caller and the state of the neuron (dissolving, non dissolving, dissolved, rewards)
 ⁃ we have to create another mapping from principal to neurons
 ⁃ returns the NeuronId if successful, an error otherwise
### getNeurons() -> [Neuron]
 ⁃ returns the neurons owned by the caller
### getNeuron(NeuronId)->Neuron
 ⁃ returns the neuron specified by the neuron id
### manageNeuron(NeuronId, arguments) -> Result<Neuron, Text>
 ⁃ dissolve the neuron and other management functionalities
### disburseTokens(NeuronId, Account) -> Result<(), Text>
 ⁃ disbursed all token associated with the neuronid to the specified account
 ⁃ staking rewards are minted to the neuron account 
### getVotingPower(Principal)-> Nat32
 ⁃ returns the voting power for a given principal
 ⁃ iterates over all neurons owned by the principal, aggregating their voting power

# gallery
## internals
 ⁃ the gallery canister is used by artists to create artist proposals and seed token holders to commit their tokens to a proposal
## interface
### createProposal(collectionSize, collectionName, royalties ...) -> Result<ProposalId,Text>
 ⁃ basically all data that has to be specified when creating a collection canister has to be specified here as well
 ⁃ this could potentially at some point result in a canister being created if the proposal id adopted
 ⁃ each proposal has a voting period associated with it, if the voting period has passed the proposal will be deleted and all the commited tokens sent back to their previous owners