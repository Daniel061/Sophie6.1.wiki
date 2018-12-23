# This is a description of the stand alone class c_MemoryCell.

This class is the storage point for all information the program learns. There are numerous attributes for each piece of information. This class is duplicated to form a group[_array_] of cells in the **c_Lobes** class called LeftLobeMemory[30000] and RightLobeMemory[30000]. **Baby 6.1** is a right brain humanoid, meaning it uses the right group[array] for primary storage and the left group[_array_] for linking storage and other things.

The cells[RightLobeMemory or LeftLobeMemory] provide functions to access and/or set the data to them. The data itself is PROTECTED. Future plans are to include code to control permissions as to who can write to it and who cannot, i.e. which functions. This will further protect the cell data.

In the RightLobeMemory, all storage indices are referenced by the token value of the data. The routine **Tokenizer()** creates an unique integer representing the string. This becomes the address of the storage location. Any requests for data for a string, i.e. "dog" is requested via its token value, such as 625. In this way, a string's memory location can be instantly located and recalled.

This method of storage does create an unordered repository but allows a no-search recall, i.e. instant.