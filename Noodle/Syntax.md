# Noodle Language Descriptor

## Overview

The Node Descriptor Language (NDL or Noodle) is a language for describing graphs of nodes and their connections. Nodes represent computational units, and connections between nodes represent the flow of data between them. NDL is used in many different contexts, including machine learning, data processing, and visual programming.

# Syntax

# Groups / Lists
**Groups** are blocks surrounded by `{}` and denote the inner content to belong to that group.

**Lists** are similar to groups except each "word" (characters separated by whitespace) are children. E.g. `tags [ Pure Development ]` means that "tags" has 2 children (Pure & Development).

## Comments
Singleline comments are denoted by `//` and multiline comments start with `/*` and end with `*/`

## Metadata
Metadata can be added to any following group with the following syntax
```
// @<Key> <Value>
```

For example this node has a metadata entry with a key of `Description` and a value of `Sums 2 numbers`. This nodes output pin called "value" also has an entry of `DisplayName` = `Sum Result`.

```
// @Description Sums 2 numbers
node add {
    inputs {
        Number a(1);
        Number b(2);
    }
    
    outputs {
        // @DisplayName Sum Result
        Number value;
    }

    tags [
        Pure
    ]
}
```

# Descriptor Types

The following is a description of the various types of elements described by NDL. The types of elements are:
- [Nodes](#nodes)
- [Graphs](#graphs)
- Functions
- Blueprints

## Nodes
Nodes simply describe the shape of a node (inputs, outputs, name etc.) and do not contain any implementation of any sort.

Nodes are defined using the following syntax:

```
node <node_name> {
    inputs {
        <input_type> <input_name>(<default_value>);
        ...
    }
    outputs {
        <output_type> <output_name>;
        ...
    }
    tags [
        <tag_1>
        <tag_2>
        ...
    ]
}
```

- `<node_name>` is the name of the node.
- `inputs` and `outputs` are optional sections that define the inputs and outputs of the node, respectively.
- `<input_type>` and `<output_type>` are the types of the input and output, respectively.
- `<input_name>` and `<output_name>` are the names of the input and output, respectively.
- `<default_value>` is the default value of the input.
- `<tag_1>`, `<tag_2>`, etc. are optional tags that can be used to annotate the node with additional information.


## Graphs

A graph describes a collection of node instances (each with a unique id), the connections between the pins on those nodes, any variables in the graph and the positions of each node.
The following is a full description, each part is explained further below

```
graph <graph_name> {
    nodes {
        <node_id> <node_type> {
            /*
            Only pins which are inputs and do not have a connection 
            can have a default value
            */
            <pin_name> <default value>;
            ...
        }
        ...
    }

    connections {
        <from_node_id>.<from_pin_name> <to_node_id>.<to_pin_name>;
        ...
    }

    variables {
        // Same syntax as inputs/outputs on the node element
        <type> <name>(<default_value>);
        ...
    }

    positions {
        <node_id> <x> <y>;
        ...
    }
}
```


### Connections

Connections between nodes are defined using the following syntax:

```
<from_node_id>.<from_pin_name> <to_node_id>.<to_pin_name>;
```

- `<from_node_id>` is the id of the node that the connection is coming from.
- `<from_pin_name>` is the name of the output that the connection is coming from.
- `<to_node_id>` is the id of the node that the connection is going to.
- `<to_pin_name>` is the name of the input that the connection is going to.

### Variables

Variables can be defined using the following syntax:

```
variables {
    <variable_type> <variable_name>(<default_value>);
    ...
}
```

- `<variable_type>` is the type of the variable.
- `<variable_name>` is the name of the variable.
- `<default_value>` is the default value of the variable. The default value is optional

### Positions

Positions of nodes can be defined using the following syntax:

```
positions {
    <node_id> <x> <y>;
    ...
}
```

- `<node_id>` is the id of the node.
- `<x>` is the x-coordinate of the node.
- `<y>` is the y-coordinate of the node.
