# Quantified Paths

## Overview

A quantified path is a variable-length path where the complete path or a part of it is repeated a specified number of times. Quantified paths are useful when you:

- Don’t know the exact number of hops required between nodes.
- Need to capture relationships at varying depths. 
- Want to simplify queries by compressing repetitive pattens.

## Quantifiers

A quantifier is written as a postfix to either an edge pattern or a parenthesized path pattern to specify how many times the pattern should repeat.

| Quantifier | Description |
| -- | -- |
| `{m,n}` | Between `m` and `n` repetitions. |
| `{m}` | Exactly `m` repetitions. |
| `{m,}` | `m` or more repetitions. |
| `{,n}` | Between `0` and `n` repetitions. |
| `*` | Between `0` and more repetitions. |
| `+` | Between `1` and more repetitions. |

A quantifier's upper bound must be at least `1`. A quantifier that can only repeat zero times, such as `{0}`, `{0,0}`, or `{,0}`, is not allowed and raises an error.

A lower bound of `0` is allowed when paired with a positive upper bound (`{0,n}`, `{,n}`, or `*`): the pattern may match zero times. In the zero-repetition case, the quantified segment is **skipped entirely**, contributing none of its own nodes or edges, and the node patterns on either side of the quantifier are merged:

- `(a)(...){0,n}(b)`: `a` and `b` collapse onto the same node, combining their conditions with logical `AND`.
- `(a)(...){0,n}`: binds each `a`.
- `(...){0,n}(b)`: binds each `b`.
- A quantifier applied to an entire standalone path pattern (no node pattern outside it) contributes nothing for the zero-repetition case; only its one-or-more-repetition matches are returned.

### Unbounded Quantifier Depth & Path Limits

- **Selectorless unbounded quantifiers (`*`, `+`, `{m,}`):** when no shortest/any selector is present, GQLDB searches up to **10 repetitions by default** and attaches a warning stating the cap. Change the default with `-unbounded-quantifier-depth` (`database.unbounded_quantifier_depth`), or write an explicit upper bound such as `{1,20}` for queries that need longer paths.
- **Shortest and `ANY` selectors:** `ANY SHORTEST`, `SHORTEST`, `ALL SHORTEST`, `ANY` (single path), and `KHOP` with an unbounded quantified edge between two nodes search to arbitrary depth rather than stopping at 10 hops (`SHORTEST k` / `ANY k` with `k > 1`, `SHORTEST k GROUPS`, lower bounds above 1, and `CHEAPEST` retain the configured default depth with a warning).
- **Configured path-result limits:** when a server path-result limit is set and a path pattern exceeds it, the query fails with an error naming the limit instead of silently truncating results (the limit is off by default; pure counts such as `RETURN count(p)` are not subject to it).

## Example Graph

<center><img src="images/quantified-paths-example.jpg"/></center>

```gql
INSERT (jack:User {_id: "U01", name: "Jack"}), (mike:User {_id: "U02", name: "Mike"}),
       (c1:Device {_id: "Comp1"}), (c2:Device {_id: "Comp2"}),
       (c3:Device {_id: "Comp3"}), (c4:Device {_id: "Comp4"}),
       (jack)-[:Owns]->(c1), (mike)-[:Owns]->(c4),
       (c1)-[:Flows {packets: 20}]->(c2), (c1)-[:Flows {packets: 30}]->(c4),
       (c2)-[:Flows {packets: 34}]->(c3), (c2)-[:Flows {packets: 12}]->(c4),
       (c3)-[:Flows {packets: 74}]->(c4)
```

## Building Quantified Paths

When writing a quantified path to its full form:

- **Two consecutive node patterns** are merged into a single node pattern with their filtering conditions combined using logical `AND`.
- **Two consecutive edge patterns** are implicitly connected by an empty node pattern.

### Quantified Edge

Edge patterns can be directly followed by a quantifier, and both the full and abbreviated edge patterns are supported.

<center><img src="images/quantified-paths-1.jpg"/></center>

### Quantified Entire Path

You can enclose the entire path pattern in parentheses `()` and append a quantifier.

<center><img src="images/quantified-paths-2.jpg"/></center>

### Quantified Partial Path

You can enclose part of a path pattern in parentheses `()` and append a quantifier for it.

<center><img src="images/quantified-paths-3.jpg"/></center>

Another example:

<center><img src="images/quantified-paths-4.jpg"/></center>

## Examples

### Lowerbound and Upperbound

```gql
MATCH p = ({name: 'Jack'})->()-[f:Flows WHERE f.packets > 20]->{1,3}()<-({name: 'Mike'})
RETURN p
```

Result: `p`

<center><img src="images/quantified-paths-5.jpg"/></center>

### Fixed Length

```gql
MATCH p = ((:Device)->(:Device)){2}
RETURN p
```

Result: `p`

<center><img src="images/quantified-paths-6.jpg"/></center>

### Fixed Lowerbound

```gql
MATCH ({_id: 'Comp1'})->{2,}(n)
RETURN COLLECT_LIST(n._id)
```

Result:

| COLLECT_LIST(n.\_id) |
| -- |
| ["Comp4","Comp3","Comp4"] |

```gql
MATCH p = ({_id: 'Comp1'})-[f:Flows WHERE f.packets > 20]->*()
RETURN p
```

Result: `p`

<center><img src="images/quantified-paths-7.jpg"/></center>

```gql
MATCH p = ({_id: 'Comp1'})-[f:Flows WHERE f.packets > 20]->+()
RETURN p
```

Result: `p`

<center><img src="images/quantified-paths-8.jpg"/></center>

### Fixed Upperbound

```gql
MATCH p = ({name: 'Jack'})->(()-[f:Flows WHERE f.packets > 20]->()){,2}<-({name: 'Mike'})
RETURN p
```

Result: `p`

<center><img src="images/quantified-paths-9.jpg"/></center>

## Group Variables

Element variables declared within the repeatable part of a quantified path are bound to a list of nodes or edges, known as **group variables** or **group list**.

### Example Graph

<center><img src="images/quantified-paths-10.jpg"/></center>

```gql
INSERT (rowlock:User {_id: "U1", name: "rowlock", age: 24}),
       (quasar92:User {_id: "U2", name: "Quasar92", age: 29}),
       (claire:User {_id: "U3", name: "claire", age: 35}),
       (rowlock)-[:Follows {score: 2}]->(quasar92),
       (quasar92)-[:Follows {score: 3}]->(claire)
```

### Referencing Outside the Quantified Segment

Whenever a group variable is referenced outside the repeatable part of the quantified path where it is declared, it refers to a list of nodes or edges.

In this query, variables `a` and `b` represent lists of nodes encountered along the matched paths, rather than individual nodes:

```gql
MATCH p = ((a)-[]->(b)){1,2}
RETURN p, a, b
```

Result:

<table>
  <thead>
    <tr>
      <th style="width:45%">p</th>
      <th>a</th>
      <th>b</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
<center><img src="images/quantified-paths-11.jpg"/></center>
      </td>
      <td><pre>[
  {
    "id": "U1",
    "uuid": "662445893244688851",
    "labels": [
      "User"
    ],
    "properties": {
      "name": "rowlock",
      "age": 24
    }
  }
]</pre></td>
      <td><pre>[
  {
    "id": "U2",
    "uuid": "662445893244688872",
    "labels": [
      "User"
    ],
    "properties": {
      "name": "Quasar92",
      "age": 29
    }
  }
]</pre></td>
    </tr>
    <tr>
      <td>
<center><img src="images/quantified-paths-12.jpg"/></center>
      </td>
      <td><pre>[
  {
    "id": "U1",
    "uuid": "662445893244688851",
    "labels": [
      "User"
    ],
    "properties": {
      "name": "rowlock",
      "age": 24
    }
  },
  {
    "id": "U2",
    "uuid": "662445893244688872",
    "labels": [
      "User"
    ],
    "properties": {
      "name": "Quasar92",
      "age": 29
    }
  }
]</pre></td>
      <td><pre>[
  {
    "id": "U2",
    "uuid": "662445893244688872",
    "labels": [
      "User"
    ],
    "properties": {
      "name": "Quasar92",
      "age": 29
    }
  },
  {
    "id": "U3",
    "uuid": "662445893244688893",
    "labels": [
      "User"
    ],
    "properties": {
      "name": "claire",
      "age": 35
    }
  }
]</pre></td>
    </tr>
    <tr>
      <td>
<center><img src="images/quantified-paths-13.jpg"/></center>
      </td>
      <td><pre>[
  {
    "id": "U2",
    "uuid": "662445893244688872",
    "labels": [
      "User"
    ],
    "properties": {
      "name": "Quasar92",
      "age": 29
    }
  }
]</pre></td>
      <td><pre>[
  {
    "id": "U3",
    "uuid": "662445893244688893",
    "labels": [
      "User"
    ],
    "properties": {
      "name": "claire",
      "age": 35
    }
  }
]</pre></td>
    </tr>
  </tbody>
</table>
        
To aggregate the group variables, use the `FOR` statement to expand it into individual records:

```gql
MATCH path = ()-[edges]->{1,2}()
CALL (path, edges) {
  FOR edge IN edges
  RETURN sum(edge.score) AS scores 
}
FILTER scores > 2
RETURN path, scores
```

Result:

<table>
  <thead>
    <tr>
      <th style="width:80%">p</th>
      <th>scores</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
<center><img src="images/quantified-paths-14.jpg"/></center>
      </td>
      <td>3</td>
    <tr>
    <tr>
      <td>
<center><img src="images/quantified-paths-15.jpg"/></center>
      </td>
      <td>5</td>
    </tr>
  </tbody>
</table>

The following query throws syntax error since `a` and `b` are lists:

<p tit="GQL - Syntax Error"></p>

```gql
MATCH p = ((a)-[]->(b)){1,2}
WHERE a.age < b.age
RETURN p
```

### Referencing Inside the Quantified Segment

A group variable has a singleton reference only when it is referenced within the repeatable part of the quantified path where it is declared.

In this query, `a` and `b` are treated as singletons that represent individual nodes. The condition `a.age < b.age` is evaluated for each pair of nodes `a` and `b` as the path is matched:

```gql
MATCH p = ((a)-[]->(b) WHERE a.age < b.age){1,2}
RETURN p
```

Result: `p`

<center><img src="images/quantified-paths-16.jpg"/></center>
