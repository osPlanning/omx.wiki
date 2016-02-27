In transportation modeling applications, a matrix is a data structure that stores attributes of the relationships between pairs of entities.

In the canonical travel application, a matrix is a set of “trip tables”, where each trip table has an identical square matrix structure with the same number of rows and columns.  Each row (conventionally) represents an “Origin”, each column a “Destination”, and each cell contains the number of trips passing from Origin to Destination.  Not all cells are populated, and the matrix is not necessarily symmetrical (that is, the Origin/Destination cell may not have the same value as the Destination/Origin cell).  The matrix may contain multiple trip tables, often for different trip purposes (Home-Based Work, Non-Home Based, etc.).  The Origins and Destinations are an ordered list of locations collectively known as “Zones”.

The essential elements that have to be conveyed about a matrix are, at a minimum, the number of zones, and the type of data contained in the matrix cells.

In most practical applications, additional information is required for a matrix to be usable.  In particular, additional metadata about the zones is desirable:  rather than just being used as a logical index into a table of data, a zone usually refers to a certain geographic region (so some spatial representation of the zone set is desirable), and zone numbers may not be numeric – strictly speaking, even if they look like numbers, they are “labels” that must be mapped to a packed range of integers from 1 to “Number of Zones”.  Additional metadata (e.g. textual description of the zone) may also be available (and desirable to communicate).

Also, metadata about the values in the matrix is also desirable (e.g. numeric precision, interpretation of the cell value as traffic flow, impedance, accessibility, etc.).

In summary, the matrix format needs these elements:

    Metadata (singleton for matrix)
        Description
    Row Dimension
        Zone Metadata
    Column Dimension
        Zone Metadata
    Table (arbitrary number of instances)
        Metadata
        Data Type

A Note on Networks:  Transportation networks, though usually conceived as a separate type of data structure from matrices, are conveniently represented as “adjacency matrices”.  A network-as-matrix stores attributes of the “link” (the values) between “nodes” (equivalent to zones).  In fact, transportation networks are usually stored as an adjacency matrix, with A and B (I/J in the matrix parlance) keys and a series of attributes associated with the A/B relationship.   A key complication to the matrix representation of a transportation network is that most real-world transportation networks include some kind of turn penalty or turn prohibition information that is attached to individual nodes or possibly node sequences (e.g. as in the commercial NavTeq network data structure).  Such information is used to provide additional information in short-hand for path-building applications using the network structure.  Turn penalties can be viewed as an additional set of relationships that attribute a value (the penalty or prohibition) to the relationship between adjacent links (i.e. links that share a node).  The more complex NavTeq structure lists sequences of links that are controlled (e.g. time-limited left turns) or prohibited (e.g. no U-turn using a cross-segment crossing a dualized roadway).  In summary, a transportation network can be considered a matrix with additional structured attribute information associated with the nodes regarding relationships between the links.  It may be desirable to exploit this common conceptual structure in elaborating compatible data interchange formats for matrix and network data.