# What is a Transportation Matrix?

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