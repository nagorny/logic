```mermaid
graph TD
    subgraph NAND["Элемент NAND (nand2)"]
        N_A("A") ---> N_Y("Y = ¬(A·B)")
        N_B("B") ---> N_Y
    end

    subgraph DFF["D-триггер master-slave (dff_nand) — 10 NAND"]
        D_IN("D") --> g1
        D_IN --> g0
        CLK_IN("CLK") --> g1
        CLK_IN --> g2
        CLK_IN --> g5

        g0("g0: NAND(D,D) → D̄") --> g2
        g1("g1: NAND(D,CLK) → S̄1") --> g3
        g2("g2: NAND(D̄,CLK) → R̄1") --> g4

        g3("g3: NAND(S̄1,Q̄1) → Q1") --> g4
        g3 --> g6
        g4("g4: NAND(R̄1,Q1) → Q̄1") --> g3
        g4 --> g7

        g5("g5: NAND(CLK,CLK) → CLK̄") --> g6
        g5 --> g7

        g6("g6: NAND(Q1,CLK̄) → S̄2") --> g8
        g7("g7: NAND(Q̄1,CLK̄) → R̄2") --> g9

        g8("g8: NAND(S̄2,Q̄) → Q") --> g9
        g9("g9: NAND(R̄2,Q) → Q̄") --> g8

        Q_OUT("Q") ~~~ g8
        QB_OUT("Q̄") ~~~ g9

        style g0 fill:#e8f5e9
        style g1 fill:#e3f2fd
        style g2 fill:#e3f2fd
        style g3 fill:#fff3e0
        style g4 fill:#fff3e0
        style g5 fill:#f3e5f5
        style g6 fill:#e3f2fd
        style g7 fill:#e3f2fd
        style g8 fill:#fff3e0
        style g9 fill:#fff3e0
    end
   subgraph COUNTER["4-разрядный суммирующий счётчик (counter_4bit)"]
        CLK("CLK") --> FF0 & FF1 & FF2 & FF3

        subgraph FF0["Разряд 0"]
            ff0["D-триггер<br/>D₀ = Q̄₀"]
            Q0("Q₀")
            Q0 -->|"Q̄₀ = D₀"| ff0
            ff0 --> Q0
        end

        subgraph XOR1["XOR — 4 NAND"]
            x1_1("NAND")
            x1_2("NAND")
            x1_3("NAND")
            x1_4("NAND → D₁")
        end

        subgraph FF1["Разряд 1"]
            ff1["D-триггер<br/>D₁ = Q₁ ⊕ Q₀"]
        end

        subgraph AND_XOR2["AND(2 NAND) + XOR(4 NAND)"]
            a2_1("NAND") --> a2_2("NAND → Q₁·Q₀")
            x2_1("NAND")
            x2_2("NAND")
            x2_3("NAND")
            x2_4("NAND → D₂")
        end

        subgraph FF2["Разряд 2"]
            ff2["D-триггер<br/>D₂ = Q₂ ⊕ (Q₁·Q₀)"]
        end

        subgraph AND_XOR3["AND(2 NAND) + XOR(4 NAND)"]
            a3_1("NAND") --> a3_2("NAND → Q₂·Q₁·Q₀")
            x3_1("NAND")
            x3_2("NAND")
            x3_3("NAND")
            x3_4("NAND → D₃")
        end

        subgraph FF3["Разряд 3"]
            ff3["D-триггер<br/>D₃ = Q₃ ⊕ (Q₂·Q₁·Q₀)"]
        end
        Q0 --> XOR1
        Q0 --> AND_XOR2
        Q0 --> AND_XOR3

        FF0 -->|"Q₀"| XOR1
        XOR1 -->|"D₁ = Q₁⊕Q₀"| FF1
        FF1 -->|"Q₁"| AND_XOR2
        AND_XOR2 -->|"D₂ = Q₂⊕(Q₁·Q₀)"| FF2
        FF2 -->|"Q₂"| AND_XOR3
        AND_XOR3 -->|"D₃ = Q₃⊕(Q₂·Q₁·Q₀)"| FF3

        OUT("Q₃ Q₂ Q₁ Q₀")
        FF0 --> OUT
        FF1 --> OUT
        FF2 --> OUT
        FF3 --> OUT
    end

    style CLK fill:#ffcdd2
    style OUT fill:#c8e6c9
    style FF0 fill:#e8eaf6
    style FF1 fill:#e8eaf6
    style FF2 fill:#e8eaf6
    style FF3 fill:#e8eaf6
```
