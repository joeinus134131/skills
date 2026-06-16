# NetList Algorithms — NexFluX Reference

## Union-Find untuk Net Merging

Ketika user menggambar kabel dari Pin A ke Pin B, dan Pin B sudah terhubung ke Pin C via kabel sebelumnya, ketiga pin harus berada dalam satu "net" yang sama.

```typescript
class UnionFind {
  private parent: Map<string, string> = new Map();
  private rank: Map<string, number> = new Map();

  private find(x: string): string {
    if (!this.parent.has(x)) {
      this.parent.set(x, x);
      this.rank.set(x, 0);
    }
    if (this.parent.get(x) !== x) {
      // Path compression
      this.parent.set(x, this.find(this.parent.get(x)!));
    }
    return this.parent.get(x)!;
  }

  union(a: string, b: string): boolean {
    const rootA = this.find(a);
    const rootB = this.find(b);
    if (rootA === rootB) return false; // sudah terhubung

    // Union by rank
    if ((this.rank.get(rootA) ?? 0) < (this.rank.get(rootB) ?? 0)) {
      this.parent.set(rootA, rootB);
    } else if ((this.rank.get(rootA) ?? 0) > (this.rank.get(rootB) ?? 0)) {
      this.parent.set(rootB, rootA);
    } else {
      this.parent.set(rootB, rootA);
      this.rank.set(rootA, (this.rank.get(rootA) ?? 0) + 1);
    }
    return true;
  }

  connected(a: string, b: string): boolean {
    return this.find(a) === this.find(b);
  }
  
  getNetId(pin: string): string {
    return this.find(pin); // root node = net identifier
  }
}
```

## Short Circuit Detection

Short circuit = VCC dan GND berada di net yang sama.

```typescript
function detectShortCircuit(netlist: NetList, uf: UnionFind): ShortCircuit[] {
  const shorts: ShortCircuit[] = [];
  
  // Cari semua net yang mengandung VCC pin
  const vccNets = new Set<string>();
  const gndNets = new Set<string>();
  
  for (const [pinKey, netId] of netlist.pinToNet) {
    const pin = netlist.getPin(pinKey);
    if (pin.type === 'VCC') vccNets.add(uf.getNetId(netId));
    if (pin.type === 'GND') gndNets.add(uf.getNetId(netId));
  }
  
  // Interseksi = short circuit
  for (const netId of vccNets) {
    if (gndNets.has(netId)) {
      shorts.push({ netId, severity: 'critical' });
    }
  }
  
  return shorts;
}
```

## Net State Resolution

Ketika multiple driver terhubung ke satu net, state net = OR dari semua driver output.
(Simplifikasi — untuk WIRED-AND logic seperti I2C open-drain, butuh logika khusus.)

```typescript
type DriveStrength = 'strong-high' | 'strong-low' | 'weak-high' | 'weak-low' | 'floating';

function resolveNetState(drivers: DriveStrength[]): PinState {
  // Priority: strong > weak > floating
  if (drivers.some(d => d === 'strong-high')) return 1;
  if (drivers.some(d => d === 'strong-low')) return 0;
  if (drivers.some(d => d === 'weak-high')) return 1;
  if (drivers.some(d => d === 'weak-low')) return 0;
  return 'Z'; // floating
}
```
