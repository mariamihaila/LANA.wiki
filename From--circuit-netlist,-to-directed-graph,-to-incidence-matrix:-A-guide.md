Let's look at an example: 

*** add picture of circuit schematic *** 
The netlist is divided up into three sublocks (order of subblocks does not matter) - the resistor subblock, the voltage source subblock, and the current source subblock. Each subblock is converted to a graph of the node connectivity, with each netlist row coreresponding to an edge. Let's take each subblock one at a time. 

The resistor sublock: 
There are 10 resistors in the circuit. 

      R 0 5 1   - >   e1
      R 1 5 1   - >   e2
      R 1 2 1   - >   e3
      R 5 8 1   - >   e4
      R 5 8 1   - >   e5
      R 5 6 1   - >   e6
      R 3 6 1   - >   e7
      R 6 8 1   - >   e8
      R 4 3 1   - >   e9
      R 6 7 1   - >   e10

The voltages source subblock:

The current source subblock: 

*** Draw the directed graph *** 



```cpp

    for(int i = 0; i < m; i++){
        
        cin >> type >> node1 >> node2 >> value;
        
        
        if(type.front() == 'R'){
            mr_count++;

            Resistor.set(mr_count, 0, value);
            A_rg.set(mr_count, node1, 1);
            A_rg.set(mr_count, node2, -1);
        }
        
        if(type.front() == 'V'){
            mv_count++;

            V_source.set(mv_count, 0, value);
            A_vg.set(mv_count, node1, 1);
            A_vg.set(mv_count, node2, -1);
            
        }
        
        if(type.front() == 'I'){
            mi_count++;

            I_source.set(mi_count, 0, value);
            A_ig.set(mi_count, node1, 1);
            A_ig.set(mi_count, node2, -1);
        }
        
    }
````

      