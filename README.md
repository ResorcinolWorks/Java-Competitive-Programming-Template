# Java Competitive Programming Template

A ready-to-use `Main.java` template for competitive programming with:
- fast I/O (`FastReader`, `FastWriter`)
- common utilities (mod math, gcd, prime checks, binary search)
- data structures (`DSU`, `FenwickTree`, `LRUCache`)
- local debug and local file-based testing support

## Files

- `Main.java` - full CP template + sample `solve()`
- `input.txt` - local input file (create manually)
- `output.txt` - local output file (generated in local mode)

## How Local vs Online Works

The template uses:

```java
static boolean isLocal = System.getProperty("ONLINE_JUDGE") == null;
```

- **Local mode** (`ONLINE_JUDGE` not set):
  - reads from `input.txt`
  - writes to `output.txt`
  - enables debug prints with `debug(...)`
- **Online judge mode** (`ONLINE_JUDGE` set):
  - reads from standard input
  - writes to standard output

## Run Locally

1. Create an `input.txt` file in the same folder.
2. Compile:

```bash
javac Main.java
```

3. Run:

```bash
java Main
```

4. Check output in `output.txt`.

## Run Like Online Judge (stdin/stdout)

If you want to test stdin/stdout behavior locally:

```bash
javac Main.java
java -DONLINE_JUDGE=1 Main < input.txt
```

## Multiple Test Cases

In `main`, uncomment:

```java
// t = in.nextInt();
```

when your problem has multiple test cases.

## Where to Write Solution

Implement problem logic inside:

```java
static void solve(FastReader in, FastWriter out) throws IOException
```

The current sample inside `solve()` demonstrates the classic transform `n -> m` minimum operations approach.

## Suggested Customization

- Remove unused helpers before submission if you prefer smaller files.
- Keep only utility methods you use most often.
- Add your own snippets (segment tree, BFS/DFS templates, combinatorics, etc.).
