$content=get-content("C:\Users\mahbabu\Desktop\nani.txt") 
$tmp=""
$result=""
$email=""
foreach($i in $content){

    if($i.StartsWith("/*") -eq "True"){
        $result=$result+"^"+$email
        echo "$result" >> "C:\Users\mahbabu\Desktop\res2.txt"
        $result = "^"
        $email=""
    
    }
    else{

    if($i.Length -gt 0){
    $m=$i.split(":")
    if($m[0] -eq "insert_job" -or $m[0] -eq "notification_msg"){
        $result=$result+"^"+$m[1]
        }
     if($m[0] -eq "max_run_alarm"){
         $result=$result+"^"+$m[1]+":"+$m[2]
     }
    if($m[0] -eq "notification_emailaddress"){
        $email=$email+$m[1]+","
    
    }
    }
    
    }
    
    
}
$result=$result+"^"+$email
echo "$result" >> "C:\Users\mahbabu\Desktop\res2.txt"

