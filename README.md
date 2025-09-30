/**
 * collab_crdt.ts
 *
 * Simplified sequence CRDT (RGA-like) for collaborative text editing.
 *
 * Run:
 *   ts-node src/collab_crdt.ts
 */
type Op = { id:string; type:'insert'|'delete'; posId?:string; char?:string; actor:string; ts:number };
class RGA {
  ops: Op[] = [];
  apply(op: Op) { this.ops.push(op); this.ops.sort((a,b)=>a.ts - b.ts || a.actor.localeCompare(b.actor)); }
  // build text by replaying inserts and deletes
  value(): string {
    const nodes: { id:string; char:string; tombstone:boolean }[] = [];
    for (const op of this.ops) {
      if (op.type === 'insert' && op.char) {
        nodes.push({ id: op.id, char: op.char, tombstone:false });
      } else if (op.type === 'delete' && op.posId) {
        const n = nodes.find(x => x.id === op.posId);
        if (n) n.tombstone = true;
      }
    }
    return nodes.filter(n=>!n.tombstone).map(n=>n.char).join('');
  }
}

// demo
(function demo(){
  const a = new RGA();
  a.apply({ id:'1', type:'insert', char:'H', actor:'A', ts:1 });
  a.apply({ id:'2', type:'insert', char:'i', actor:'A', ts:2 });
  const b = new RGA();
  b.apply({ id:'3', type:'insert', char:'!', actor:'B', ts:1 });
  // merge
  const merged = new RGA();
  a.ops.concat(b.ops).forEach(o=>merged.apply(o));
  console.log('Merged text:', merged.value());
})();
