AIC is the Apple Interrupt Controller. These are some scattered RE notes.

Apple likes to use a particular SET/CLR register pair style:

* SET: reads current state, writes set bits set to 1
* CLR: reads current state, writes clear bits set to 1

## Registers

| Address       | Bits | Name                | Description   
|     :--       |  :-: |       :--           |     :--       
| 0x23b100000   | 32   |                     |
| 0x23b100010   | 32   | GLOBAL_CFG?         |   (impl bits: f8fffff1)
| 0x23b102000   | 32   |                     |   interrupt acks, IPIs, etc  
| 0x23b102004   | 32   | IRQ_REASON          |   
| 0x23b102008   | 32   | IPI_FLAG_SET        | 
| 0x23b10200c   | 32   | IPI_FLAG_CLR        | 
| 0x23b102024   | 32   | IPI_MASK_SET        | 
| 0x23b102028   | 32   | IPI_MASK_CLR        | 
| 0x23b103000   | 32   | IRQ_TGT             |   1 per reg, CPU bitfield each reg  
| 0x23b104000   | 32   | SW_GEN_SET          |   bitfields 
| 0x23b104080   | 32   | SW_GEN_CLR          |   bitfields  
| 0x23b104100   | 32   | IRQ_MASK_SET        |     
| 0x23b104180   | 32   | IRQ_MASK_CLR        |    

```
0000~ global stuff
  0010: GLOBAL_CFG? (impl bits: f8fffff1)
2000~ interrupt acks, IPIs, etc

3000~ IRQ_TGT (1 per reg, CPU bitfield each reg)
4000~ SW_GEN_SET (bitfields)
4080~ SW_GEN_CLR (bitfields)
4100~ IRQ_MASK_SET (bitfields)
4180~ IRQ_MASK_CLR
4200~ HW_IRQ_MON (current interrupt line state?)

8020 Low 32 bits of MSR CNTPCT_EL0 (system timer)
8028 High 32 bits of MSR CNTPCT_EL0 (system timer)

2004 IRQ_REASON
2008 IPI_FLAG_SET
200c IPI_FLAG_CLR
2024 IPI_MASK_SET
2028 IPI_MASK_CLR
```

## Usage

IPI flow:

* Write bit to IPI_FLAG_SET
* ARM IRQ asserted
* Read IRQ_REASON
    * IPI is masked in IPO_MASK
    * ARM irq is desasserted
* Write bit to IPI_FLAG_CLR
* Write bit to IPI_MASK_CLR
    * IPI is unmasked
    * if IPI_FLAG was not cleared, ARM irq would reassert here

HW irq flow:

* Set target bitfield in IRQ_TGT
* Write bit to IRQ_MASK_CLR
* (later) HW IRQ asserted
* Read IRQ_REASON
    * IRQ_MASK is automatically set
    * ARM irq is desasserted
* (clear the IRQ in the specific hardware)
* Write bit to IRQ_MASK_CLR
    * IRQ is unmasked
    * if hardware line was not cleared, ARM irq would reassert here

There are 11 targets? CPUs 0-7 and some auxiliary ones?
        
Bits set in SW_GEN are ORed with the hardware IRQ lines
        
serial IRQ?: `000000023b104220 a0000000 00000000 00400000`


## Timer

The system timer is the standard ARM64 MSR stuff, and bypasses AIC. It is wired straight to FIQ.
