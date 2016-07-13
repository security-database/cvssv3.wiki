Welcome to the cvssv3 wiki!

## What is CVSS 

Taken from Fisrt.org website:
>- First, it provides standardized vulnerability scores. When an organization uses a common algorithm for scoring vulnerabilities across all IT platforms, it can leverage a single vulnerability management policy defining the maximum allowable time to validate and remediate a given vulnerability. 
- Next, it provides an open framework. Users may be confused when a vulnerability is assigned an arbitrary score by a third party. With CVSS, the individual characteristics used to derive a score are transparent.
- Finally, CVSS enables prioritized risk. When the environmental score is computed, the vulnerability becomes contextual to each organization, and helps provide a better understanding of the risk posed by this vulnerability to the organization.

##How to use the Class

###Installation
via composer:

```php
composer require security-database/cvss
```

###Usage

Create a new vector.
```php
try {
	$cvss = new SecurityDatabase\Cvss\Cvss3();
	$cvss->register("CVSS:3.0/AV:N/AC:H/PR:H/UI:R/S:U/C:L/I:L/A:N/E:P/RL:W/CR:L/IR:L/MAV:A/MAC:H/MPR:L/MUI:N/MS:U/MC:L/MI:L/MA:L");

} catch (Exception $e) {
	print $e->getCode()." : ".$e->getMessage();
}
```
###CVSSv3 Input Vector
All field must be '/Field:value' for concatenation purpose.

#### Head (Mandatory)

- CVSS:3.0 -> header

####Base (Mandatory)

- Attack Vector, AV -> [N,A,L,P]
- Attack Complexity, AC -> [L,H]
- Privileges Required, PR -> [N,L,H]
- User Interaction, UI -> [N,R]
- Scope, S -> [U,C]
- Confidentiality, C -> [H,L,N]
- Integrity, I -> [H,L,N]
- Availability, A -> [H,L,N]

####Temporal (Not Mandatory)

- Exploit Code Maturity, E -> [X,H,F,P,U]
- Remediation Level, RL -> [X,U,W,T,O]
- Report Confidence, RC -> [X,C,R,U]

####Environmental (Not Mandatory)

- Confidentiality Req., CR -> [X,H,M,L]
- Integrity Req., IR -> [X,H,M,L]
- Availability Req., AR -> [X,H,M,L]
- Modified Attack Vector, MAV -> [X,N,A,L,P]
- Modified Attack Complexity, MAC -> [X,L,H]
- Modified Privileges Required, MPR -> [X,N,L,H]
- Modified User Interaction, MUI -> [X,N,R]
- Modified Scope, MS -> [X,U,C]
- Modified Confidentiality, MC -> [X,N,L,H]
- Modified Integrity, MI -> [X,N,L,H]
- Modified Availability, MA -> [X,N,L,H]

####Exemples (from First Website)

For example, a vulnerability with Base metric values of, "Attack Vector: Network, Attack Complexity: Low, Privileges Required: High, User Interaction: None, Scope: Unchanged, Confidentiality: Low, Integrity: Low, Availability: None" and no specified Temporal or Environmental metrics would produce the following vector:
CVSS:3.0/AV:N/AC:L/PR:H/UI:N/S:U/C:L/I:L/A:N

The same example with the addition of "Exploitability: Functional, Remediation Level: Not Defined," and with the metrics in a non-preferred ordering would produce the following vector:
CVSS:3.0/S:U/AV:N/AC:L/PR:H/UI:N/C:L/I:L/A:N/E:F/RL:X

###Ouput

####Scores

Get scores of every piece of the vector (array());
```php
print_r($cvss->scores);
/*
Array
(
    [AV] => 0.85
    [AC] => 0.44
    [PR] => 0.27
    [UI] => 0.62
    [C] => 0.22
    [I] => 0.22
    [A] => 0
    [E] => 0.94
    [RL] => 0.97
    [CR] => 0.5
    [IR] => 0.5
    [MAV] => 0.62
    [MAC] => 0.44
    [MPR] => 0.62
    [MUI] => 0.85
    [MC] => 0.22
    [MI] => 0.22
    [MA] => 0.22
    [RC] => 1
    [AR] => 1
)*/

####Sub Scores

Sub Scores used to calculate Scores in formula.

```php
print_r($cvss->calcul);
/*
Array
(
    [ISCbase] => 0.3916
    [ISC] => 2.514072
    [ESC] => 0.514634472
    [BS] => 3.1
    [TS] => 2.9
    [MESC] => 1.181753232
    [ISCmodified] => 0.382162
    [MISS] => 2.45348004
    [ES] => 3.4
)
*/
```

####Formula
Formula can be complex. An update could be implemented to show formula with name.

```php
print_r($cvss->formula);

/*
Array
(
    [ISCbase] => 1 - ( ( 1 - 0.22 ) * ( 1 - 0.22 ) * ( 1 - 0 ) )
    [ISC] => 6.42 * 0.3916
    [ESC] => 8.22 * 0.85 * 0.44 * 0.27 * 0.62
    [BS] => round_up( min( 10 , 2.514072 + 0.514634472 ) )
    [TS] => round_up( 3.1 * 0.94 * 0.97 * 1)
    [MESC] => 8.22 * 0.62 * 0.44 * 0.62 * 0.85
    [ISCmodified] => min( 0.915, 1 - ( ( 1 - 0.22 * 0.5 ) * ( 1 - 0.22 * 0.5 ) * ( 1 - 0.22 * 1 ) ) )
    [MISS] => 6.42 * 0.382162
    [ES] => round_up(min(10 , (2.45348004 + 1.181753232 ) * 0.94 * 0.97 * 1),1)
) */
```
