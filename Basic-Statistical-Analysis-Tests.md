## Descriptive Statistics 

Simplest six summary stats
`summary(df$var)`

## Descriptives 
```
describe(df[,
                c(
					"Continuous Variables"
                )
                ])

describeBy(
  df[,
         c(
           "Continuous Variables"
         )
         ],
            group = df$`Group Variable`)
```




