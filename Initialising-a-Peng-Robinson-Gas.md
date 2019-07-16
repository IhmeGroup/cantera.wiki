`spec = ct.Species.listFromFile('RANPEHATmin.cti')`

`rxns = ct.Reaction.listFromFile('RANPEHATmin.cti')`

`gas = ct.Solution(thermo='PengRobinsonGas', kinetics='GasKinetics',`
    `species=spec, reactions=rxns, transport_model='Chung')`
