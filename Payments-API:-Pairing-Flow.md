# Overview
If servicing multi-outlet (or multi-lane) merchants, then your payment integration needs to have some concept of association between **Vend Registers** and **Payment Terminals**, so that your web service knows which terminal in the store - or in the country - a transaction is intended for. 

We call the method the user follows to create this association the **Pairing Flow**. And will aim to describe the best practice for pairing here.

**If you are getting ahead of yourself, see the** [Getting Started Guide](https://github.com/vend/developer-wiki/wiki/Payments-API:-Getting-Started).

#### Registers in Vend
_A register in Vend refers to a place in an outlet (or store), where goods or services are sold from. This means that a register is its own device, iPad or computer, and needs its own ability to take payments. For this reason we recommend associating each individual register in Vend with a Payment terminal (by serial number)._

