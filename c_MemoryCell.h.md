# This is a description of the stand alone class c_MemoryCell.

This class is the storage point for all information the program learns. There are numerous attributes for each piece of information. This class is duplicated to form a group[_array_] of cells in the **c_Lobes** class called LeftLobeMemory[] and RightLobeMemory[]. **Baby 6.1** is a right brain humanoid, meaning it uses the right group[array] for primary storage and the left group[_array_] for linking storage and other things.

The cells[RightLobeMemory or LeftLobeMemory] provide functions to access and/or set the data to them. The data itself is PROTECTED. Future plans are to include code to control permissions as to who can write to it and who cannot, i.e. which functions. This will further protect the cell data.

In the RightLobeMemory, all storage indices are referenced by the token value of the data. The routine **Tokenizer()** creates an unique integer representing the string. This becomes the address of the storage location. Any data requests for a string, i.e. "dog" is requested via its token value, such as 625. In this way, a string's memory location can be instantly located and recalled.

This method of storage does create an unordered repository but allows a no-search recall, i.e. instant. The draw back is that the array has to be large enough to handle the largest token value but in today's computing world, memory is not nearly as expensive as when I first started writing code. I see this trade-off for speed as acceptable.

Below is the actual template of the class. Improvements and/or modifications with be updated here.

This copy is current as of 12/23/2018

#ifndef C_MEMORYCELL_H
#define C_MEMORYCELL_H
#include <string>

using namespace std;
class c_MemoryCell
{
    public:
        c_MemoryCell();
        virtual ~c_MemoryCell();

    protected:

    private:
        string pCellData;          // the raw data
        string pCellDataLC;        // raw data in lower case
        char pCellPurpose;         // s-sentence w-word r-response m-memory
        char pWordType;            // n-noun v-verb p-pronoun a-adjective d-determiner(the) r-subject representative(it that) u-unknown c-connecting word(and)  C(cap) Contraction word
                                   // n-noun p-pronoun v-verb q-question word a-adjective r-subject replacement P(cap) ProperNoun i.e. name A(cap) Adverb D(cap) Direct Object I(LC) Indirect object
                                   // s - plural possessive
                                   // initialize to 'u'
                                   // the decision on this word type is made elsewhere
        char SecondaryType;        // Could be used as another type i.e. light-n light red - A box is light -a
        char AlternateType;        // some words without modification could have a third type (All type references conform to pWordType definitions)
        char GenderClass;          // n - neutral e- either m - male only f - female only
        bool pIsRoot;              // the root of a word
        bool pIsSet;               // Has been set with data before
        int  pNextVerb;            // pointer to next verb
        int  pNextNoun;            // pointer to next noun
        int  AdjectiveList[15][4]; // points to linked adjectives with verbs [0][0] = Adjective [0][1]..[0][3] = verbs
        int  AdjectiveCount;       // the number of adjectives here
        int  pToken;               // the token value of this data



    public:
        int    GetAdjectiveCount(){return AdjectiveCount;}
        char   GetSecondaryType(){return SecondaryType;}
        void   SetSecondaryType(char Type){SecondaryType = Type;}
        char   GetAlternateType(){return AlternateType;}
        void   SetAlternateType(char Type){AlternateType = Type;}
        string GetpCellDataString(){return pCellData;}
        string GetpCellDataLC(){return pCellDataLC;}
        void   SetpCellDataLC(string newData){pCellDataLC=newData;}
        char   GetpCellPurpose(){return pCellPurpose;}
        void   SetpCellPurpose (char NewData){pCellPurpose = NewData;}
        char   GetpWordType(){return pWordType;}
        void   SetpWordType(char NewData){pWordType = NewData;}
        bool   GetpIsRoot(){return pIsRoot;}
        void   SetpIsRoot(bool NewVal){pIsRoot = NewVal;}
        int    GetpNextVerb(){return pNextVerb;}
        void   SetpNextVerb(int NewVal){pNextVerb = NewVal;}
        int    GetpNextNoun(){return pNextNoun;}
        void   SetpToken(int NewVal){pToken=NewVal;}
        int    GetpToken(){return pToken;}
        bool   GetpIsSet() {return pIsSet;}
        void   SetGenderClass(char NewClass){GenderClass = NewClass;}
        char   GetGenderClass(){return GenderClass;}

        void SetpCellDataString(string NewData){
            pCellData = NewData;
            pIsSet = true;}


        void AccociateAdjective(int NewAdjective){                  //Stores New Tokenized Adjective at the end of the list
            int EndList; EndList = -1;
            int Matched; Matched = -1;
            for(int x =0; x <15; x++){
                if((AdjectiveList[x][0]==0) & (EndList == -1)){
                     EndList = x;}                                   //mark first occurrence of 0
                if(AdjectiveList[x][0] == NewAdjective)
                    Matched = x;
                    }
            if(!(Matched >=0))
               AdjectiveList[EndList][0]=NewAdjective;

            AdjectiveCount = EndList+1;

         }
         //-----END ACCOCIATEADJECTIVE----------------------------


        int GetAdjective(int Location){return AdjectiveList[Location][0];}

        int GetVerbWithAdjective(int AdjectiveLocation, int VerbLocation){
             return AdjectiveList[AdjectiveLocation][VerbLocation];}

        void AccociateAdjectiveWithVerb(int NewVerb,int AdjectiveToAssociate){  //Stores New Tokenized VERB with Tokenized Adjective at the end of the list 1,2,3
            int EndList;  EndList = -1;
            int Matched;  Matched = -1;
            int aMatched; aMatched = -1;
            for(int x = 0; x<15; x++){
                if(AdjectiveToAssociate == AdjectiveList[x][0])
                    aMatched = x;}

            if(!(aMatched == -1)){
            for(int x =1; x <4; x++){
                if((AdjectiveList[aMatched][x]==0) & (EndList == -1)){
                     EndList = x;}                                       //mark first occurrence of 0
                if(AdjectiveList[aMatched][x] == NewVerb)
                    Matched = x;
                    }
            if(Matched == -1)
               AdjectiveList[aMatched][EndList]=NewVerb;
            }

         }
         //-----END ACCOCIATE VERB WITH ADJECTIVE----------------------------

        int Tokenize (string str_Data)
        {
            int z;
            int y;
            int PlaceValue;
            int tmpToken;

                z = str_Data.size();
                PlaceValue = 1;
                tmpToken = 0;

                for( y = z; y > 0; y--){
                    tmpToken = tmpToken + (int(str_Data[y-1]))*PlaceValue;
                    PlaceValue ++;}
            return tmpToken;

        }
};

#endif // C_MEMORYCELL_H
