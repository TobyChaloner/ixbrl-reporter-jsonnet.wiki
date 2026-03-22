xbrl.dimensions.xbrldie:PrimaryItemDimensionallyInvalidError

The item '{http://xbrl.frc.org.uk/dpl/2025-01-01}DescriptionActivity' is not dimensionally valid

does not allow dimension

 because it is closed

What is a closed xyz? **TODO**


## CompanyTaxCalculation Error
```
       <Location>/hd:GovTalkMessage[1]/hd:Body[1]/ct:IRenvelope[1]/ct:CompanyTaxReturn[1]/ct:CompanyTaxCalculation[1]/ct:CorporationTaxChargeable[1]/ct:FinancialYearOne[1]/ct:Details[1]</Location>
        <Application>
          <Messages xmlns="http://www.govtalk.gov.uk/validation/messages/1">
            <DeveloperMessage>cvc-complex-type.2.4.b: The content of element 'ct:Details' is not complete. One of '{"http://www.govtalk.gov.uk/taxation/CT/5":Tax}' is expected.</DeveloperMessage>
          </Messages>
```
The above message is actually complaining about the contents of the table in the section called _Tax Calculation_ in the CT600.\
In 2025 this was box 330 and 380 on the CT600.

