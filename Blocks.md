Blocks are the literal building blocks of Textile's [[Threads|Threads]] infrastructure. They are the basic components for all interactions between Textile peers, from messaging, to sharing photos, to commenting and 'likeing' content—each update to a Thread is backed by a Block, and each Blocks is hash-linked to its parent, forming a traversable tree or chain of block updates—a blockchain if you will.

# Block Types

Textile Threads support ten different Block `Type`s. Each type describes a specific event or update to a Thread. From the most basic events such as a Thread Join or Leave, to more complex interactions such as a Comment or Like of a previous Block update (such as a Files Block).

| Type | Description |
|---|---|
| Merge |  |
| Ignore |  |
| Flag |  |
| Join |  |
| Leave |  |
| Announce |  |
| Message |  |
| Files |  |
| Comment |  |
| Like |  |