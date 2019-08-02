**Revenue -** 

if(revenueDate is changed){
    if(revenueStatus == PUBLISHED){
        Unpublish RM for old date
        RM.update
        Publish RM for new Date
    }else{
        get RM for revenue and unpublish it
    }
}else{
    if(revenueStatus == PUBLISHED){
        RM.update
    }else{
        get RM for revenue and unpublish it
    }
}


**Valuation -** 

if(valuationDate is changed){
    Range1 = getRange to be rebuild for oldDate
    Range 2 = getRange to be rebuild for newDate

    revenues_list = get Revenues in the (Range1 UNION Range2)

    regenerate RM for revenues_list
}else{// valuationDate same
    revenues_list = getRange to be rebuild for the date
    regenerate RM for revenues_list
}




//Revenue Multiple -> (Revenue, V1, V2)
//RM.update Method - 
will get Revenue as a arguement
if(RM doesn't exist for this Revenue){
    Create RM  // Find valuation on the same date if exists 
                //otherwise find 2 valuation
}else{
    Update RM // Find valuation on the same date if exists  
                //otherwise find 2 valuation
}


//Range to be rebuild-

    default Range = [date-24 months, date+24 months]
    if(date is extreme left){//i.e. no valuation exists in last 24 months
        ignore left side of date
    }
    if(date is extreme right){//i.e. no valuation exists in next 24 months
        ignore right side of date
    }
    if(date is not extreme){
        Range = [date-12 months, date+12 months]
        if(valuation(V') exists between [date-12 months, date)){
            temp_range1 = [V' date, date+12 months]
        }
        if(valuation(V'') exists between [date, date+12Months)){
            temp_range2 = [date, V'' Date] 
        }
        if(temp_range1 && temp_range2 exists)
            range = temp_range1 + temp_range2
        if(temp_range1 exits){
            range = (Range INTERSECTION temp_range1)   
        }  
        if(temp_range2 exits) {
            range = (Range INTERSECTION temp_range2) 
        } 
    }
    consider date as well in range
    return range