sism : shear improved smagorinksy
dyns : dynamic smagorinsky
kEps : k-espilon RAS model

| Queue/Model |     sism           |  dyns        |       kEps                   |  
| :---        |     :---:          |  :---:       |          ---:                |  
| thin        |     Cuve64         |              |                              |  
| thinlong    |     Cuve32sism     |              |                              |  
| test        |                    | Cuve16dyns   |       Cuve16kespilon         |

1. get post-processing right
2. test redistribution to processor* folders
3. uniform all the directory naming by Cuve+numberofcoeur+Model(four letters)   