# DeepEqualityReceipt

[配布ZIPをダウンロード](./DeepEqualityReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline migration receipt for **Java equality of nested arrays and deterministic deep-content hashes**. Two distinct object arrays holding distinct but equal primitive arrays can be deeply equal even when shallow equality says false. A reference-array component type can differ without changing deep equality; primitive array types remain distinct. NaNs compare equal under the supported Java value/array equality rules, while positive and negative zero differ. A matching hash alone never establishes equality.

DeepEqualityReceipt preserves selected observations across explicit proposed comparison changes, choosing only among the provided finite options. It uses a bounded synthetic acyclic graph, actual Java APIs and independent verification; it is not a general Java source analyzer, a security/hash tool or an arbitrary object comparison engine.

Japanese: README.ja.md（配布ZIP内: README.ja.md） · Evidence: VALIDATION.md（配布ZIP内: VALIDATION.md） · MIT: [LICENSE](LICENSE)

## Run offline

Python 3.10+ standard library and OpenJDK **21.0.13.1** source-file mode. Verified Linux/Python 3.12.16. POSIX pipe selection is used; other OS/JVM builds are not certified. No installs, network, credentials, application objects, arbitrary code or real files beyond the contract and output evidence. Existing outputs are never overwritten.

    python3 deep_equality.py plan examples/01-nested-shallow-vs-deep.json --out receipt.json --export result
    python3 deep_equality.py check examples/01-nested-shallow-vs-deep.json receipt.json
    python3 result/replay.py result/recipe.json --out-dir result-again

The primary example compares two Object[] roots, each containing a different int[] with the same values. Arrays.equals(Object[],Object[]) returns false; Arrays.deepEquals(Object[],Object[]) returns true. Both have identical deterministic deep-content hashes. The minimum authorized change restores the deep comparison. The exported replay runner and actual Java source are identical to the distributed originals and independent of the planner. Each .final contains canonical ASCII JSON **evidence**, not application output; .evidence.json contains all final projections, trace.json all rows. See walkthrough/ and examples/index.json.

## Contract

    {
      "version": 1,
      "steps": [
        {"old":{"op":"arrays_deep_equals_ref","arg":"A,B"},
         "choices":[{"op":"arrays_equals_ref","arg":"A,B"},
                    {"op":"arrays_deep_equals_ref","arg":"A,B"}]}
      ],
      "fixtures": {
        "Main": {
          "nodes":[
            {"kind":"ints","data":[1,2]},
            {"kind":"ints","data":[1,2]},
            {"kind":"objects","data":[0]},
            {"kind":"objects","data":[1]}
          ],
          "roots":{"A":2,"B":3,"C":0,"D":1},
          "probes":["22"]
        }
      },
      "views":[{"id":"keep","fixture":"Main","stage":1,"metric":"result","target":"old"}]
    }

- 1–24 comparison sites; distinct 1–5 policies per site, candidate first. Old need not be eligible. A comparison is read-only and independent of results from earlier sites.
- 1–6 fixtures. Each has 1–24 graph nodes. Each node has exactly kind and data. Four root indices A/B/C/D may alias. References only point to earlier node indices (no cycles). Maximum expanded node size 256 (including primitive element cells), depth 5; maximum 8 cells per array. All nodes created afresh per fixture. Explicit aliases reuse an existing node. Scalar wrappers/strings are freshly allocated to make identity deterministic within the synthetic graph; two null nodes are the same null reference.
- Scalars: null (data null); byte/short/int/long (signed 8/16/32/64-bit integer); char (integer 0..65535); bool (JSON Boolean); float/double (exact lowercase IEEE754 raw 8/16-hex-digit strings); string (0–16 UTF-16 code units in lowercase 4-hex-digit groups, including unpaired surrogates). No arbitrary object types.
- Primitive arrays: bytes/shorts/ints/longs/chars/bools/floats/doubles; data is list of the corresponding scalar values, never null elements. Reference arrays: objects (Object[]), strings (String[]), boxedints (Integer[]); data is list of earlier node indices. Typed reference arrays permit only null or corresponding scalar node type. Repeated IDs model sharing. Fixed raw float bit patterns are passed into the pinned JVM; a native representation mismatch, including a transformed bit pattern, HOLD.
- Each fixture has 0–16 distinct 1–8-byte lowercase hex probes. Stage 0 observes default roots A,B without a selected comparator; stage 1..N observes each scheduled comparison (not a mutating sequence).
- 1–60 unique views: fixture, stage, metric, target old/candidate/soft. At least one hard view. Old and candidate pin exact corresponding observations; soft may change.

### Fixed comparisons

Each policy has op and arg, where arg is a root pair such as "A,B", "C,C", "D,A".

- identity: actual Java reference ==.
- objects_equals: Objects.equals; objects_deep_equals: Objects.deepEquals.
- arrays_equals_ref / arrays_deep_equals_ref: Object[] overload of Arrays.equals/deepEquals; actual cast to Object[] first (null allowed; wrong type ClassCastException).
- arrays_equals_bytes/shorts/ints/longs/chars/bools/floats/doubles: corresponding primitive overload of Arrays.equals; actual casts (null allowed; wrong type ClassCastException).

### Observations

state (whole row), left_shape/right_shape (recursive typed data; reference-array child contents unfolded; raw floating bits and UTF-16 code units retained), same_reference (root identity), same_children (matching immediate child-reference indices or null when not two reference arrays), objects_equal, deep_equal, left_hash/right_hash (signed 32-bit deterministic deep-content hash), hash_equal, result (selected comparator Boolean/null), exception (class/null), error_count, result_agrees_deep (Boolean/null), output_hex, size (canonical evidence byte length), counts, count, status, diagnostic. The count view requires a probe from its fixture and counts non-overlapping occurrences in canonical raw-evidence bytes.

Hash is calculated by **actual Arrays.deepHashCode(new Object[]{x}) minus 31 with Java int arithmetic**. This gives the deep-content hash for the supported scalar/array/null values; null is 0. For a reference array this agrees with deepHashCode on the array itself. A primitive array is hashed by the corresponding content-based overload. Hash equality is only an observation, never a proof of equality. No identity hash values, collision search or security/cryptographic use. Raw type and identity differ from content signatures; separate shared and unshared reference-array graphs can be deeply equal. Java wrapper fresh construction is limited to the synthetic fixture and not a recommendation for application code. Shape alone does not encode complete identity graph; only root and matching immediate-child identity are explicitly observed.

## Proof and limits

The planner minimizes changed sites, then number of changed declared views relative to candidate (including soft), then lexicographic choice indices. Complete the first feasible edit depth before proof; cap counts candidate combinations (default 10000). The production model compares every needed observation with the pinned actual JVM. A mismatch anywhere in the proof depth triggers HOLD even after a feasible choice. Independently recompute the entire receipt using check. Exit 0 match/repair; exit 3 HOLD (unsupported runtime, discrepancy, cap or infeasible); exit 2 malformed/out-of-domain input, receipt mismatch or I/O. No export for HOLD. Expected cast exceptions are evidence, not a general failure. JSON input/receipt max 6 MB.

Scope excludes arbitrary classes or equals/hashCode implementations, arbitrary graphs/cycles, Java collections beyond these arrays, mutation, application object identities, deterministic identity hash, cryptographic or security claims, arbitrary program analysis/rewriting, async/concurrency, untested JVM portability, performance claims, or equivalence outside the explicit bounded contract.

## Sources

- [Java SE21 Objects](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Objects.html)
- [Java SE21 Arrays](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Arrays.html)
- [Java SE21 Double](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Double.html)
- [Java SE21 Float](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Float.html)
- [Java SE21 Object](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html)
- [Java SE21 source-file launcher](https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html#using-source-file-mode-to-launch-single-file-source-code-programs)

These APIs already supply equality and hash calculations. This tool adds finite contract search, deterministic evidence and independent/native comparison. ArrayCopyReceipt concerns System.arraycopy mutation, alias and partial writes; DeepEqualityReceipt concerns read-only structural equality, typed overloads, reference identity and content hashes.
