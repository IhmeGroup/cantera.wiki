For Single Species with Chung HP Correction: 

`spec = ct.Species.listFromFile('RANPEHATmin.cti')`

`rxns = ct.Reaction.listFromFile('RANPEHATmin.cti')`

`gas = ct.Solution(thermo='PengRobinsonGas', kinetics='GasKinetics',`
    `species=spec, reactions=rxns, transport_model='Chung')`

For Multi Species with Chung HP Correction: 

`spec = ct.Species.listFromFile('RANPEHATmin.cti')`

`rxns = ct.Reaction.listFromFile('RANPEHATmin.cti')`

`gas = ct.Solution(thermo='PengRobinsonGas', kinetics='GasKinetics',`
    `species=spec, reactions=rxns, transport_model='Blend')`

Note that Mix and Multi in default Cantera are for Ideal Gas 
