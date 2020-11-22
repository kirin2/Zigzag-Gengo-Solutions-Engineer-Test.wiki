# What is a Palindrome ?

Noun; a word, phrase, or sequence that reads the same backward as forward, e.g., madam or nurses run.

# Challenge
 
### Level 1 - Determine if string is a Palindrome

### Level 2 - Determine the longest palindromic substring

### Level 3 - Determine minimum number of cuts to list string as palindrome

## Functions 
* Sample code below uses PHP syntax
### isPalindrome(Args)
* Given a string it will return boolean true if pass Args is Palindrome else false
```PHP
/**
*This function checks if $sPalString is a Palindrome
*@param user input string
*@return [boolean] [initialize self]
*/
public static function isPalindrome($sPalString)
{
    $bRes = false;

    if( $sPalString == strrev($sPalString) ){

        $bRes = true;
    }//end if

    return $bRes;
}
```

### getLongestPal(Args)
* Given a string it will return the first hit longest palindromic substring
```PHP
/**
* This function get the first hit longest palendromic substring
*@param user input string
*@return [string] [longest Palindrome]
*/
public static function getLongestPal($sPalString)
{
     $aStrPal = str_split($sPalString);

     $sLongPal = "";

     $iLongPalLen = 0;

     foreach ($aStrPal as $idx => $cFChar) {

        foreach ($aStrPal as $idx2 => $cLChar) {
           
            $sPal = substr($sPalString, $idx,$idx2+1 ) ;

            if(self::isPalindrome($sPal) == true ){

                $sTempLen = strlen($sPal);

                if($iLongPalLen < $sTempLen){

                    $sLongPal = $sPal;

                    $iLongPalLen = $sTempLen;
                }//end if
            }//end if

        }//end foreach

    }//end foreach

    return $sLongPal;
}
```
### getMinCutPal(Args)
* Given a string it will return minimum number of cuts needed to perform on the string such that remaining substring is a palindrome
```PHP
 /**
* This function get the longest palendromic substring
*@param user input string
*@return [string] [Minimum cut and list of palindrome substring ]
*/
public static function getMinCutPal($sPalString)
{

    $aStrPal = str_split($sPalString);

    $aPalindrome = array();

    $aTempPalStr = $aStrPal;

    $sTempStrPal  = $sPalString;

    $sOutput = "";

    while ( empty($aTempPalStr) == false) {
           
        $iStart = 0 ;

        $bFoundPal = false;

        for($i= 0 ; $i < count($aTempPalStr); $i++ ){

            $iLSub = $i+1 ;

            $sPal = substr($sTempStrPal, $iStart,$iLSub) ;

                //skip checking 1 char
            if( $iLSub == 1){ continue; }

            if(self::isPalindrome($sPal) == true ){

                $bFoundPal = true;
                    
                array_push($aPalindrome, $sPal);

                array_splice($aTempPalStr, $iStart,$iLSub);

                $sTempStrPal = implode("", $aTempPalStr);

                continue;

            }//end if

        }//end for

        if($bFoundPal == false){

            array_push($aPalindrome, $aTempPalStr[0] ) ;

            array_splice($aTempPalStr, $iStart,1);

            $sTempStrPal = implode("", $aTempPalStr);
        }//end if

    }//end while


    $sOutput = count($aPalindrome) - 1 . " // " . implode(" | ",$aPalindrome);

    return $sOutput ;

}
```






