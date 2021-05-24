### Checking & Setting Working Directory

<pre><code>
# Set working directory (all slashes must be forward / not back \)
setwd("File Path")

# Get the current working directory
getwd()
</code></pre>

#### Installing & Loading Packages

This script looks to see if you have installed the packaged in the list, Installs them if you don't and then loads all the packages. 
<pre><code>
####Installing & Loading Packages###
#create list of packages
packages = c("RPostgreSQL","RPostgres","psych", "lme4", "nlme", "ggplot2", "RColorBrewer", "tidyverse", "plyr", "ggExtra", "hexbin")
#load install
package.check <- lapply(packages, FUN = function(x) {
if (!require(x, character.only = TRUE)) {
install.packages(x, dependencies = TRUE)
library(x, character.only = TRUE)
}
})
#clear objects
rm(packages, package.check)</code></pre>

### No Scientific Notation

Stops outputs from using scientific notation

`options(scipen=999)`

###Saving R Sessions
'#save particular objects to an .Rdata file that can be loaded quickly/easily next time
save(x, y, df, file="mydata.RData")

#Load the above file
load ("mydata.RData")

#Save your entire session
save.image()
Clear Working Environment (w/exceptions)`

Scripts to clear your variables/data frames from your environment 

#clear a particular object
rm(df)

#clear all 
rm(list=ls())

#clear all with exceptions
rm(list=setdiff(ls(), "X")) # X will remain


Read In/Out Data
#read in from a basic CSV file with row of headers
df <- read.csv(file="FILE NAME.csv", header=TRUE)


#read out a dataframe to a CSV
write.csv(df, "FILE NAME.csv")

#read in from an SPSS data file, requires the read.spss function from the "foreign" package; more options listed here: https://www.rdocumentation.org/packages/foreign/versions/0.8-75/topics/read.spss

data <- read.spss("Revere PowerUp ESSA Strong Data File.sav", 
                  use.value.labels = TRUE, 
                  to.data.frame = TRUE,
                  use.missings = TRUE)

#Other options: header (default=TRUE), stringsAsFactors (default=TRUE), row.names (default=TRUE)
Connecting to Databases
library(DBI)

AWS <- dbConnect(drv = RMySQL::MySQL(),
                 host = "concord-db-readonly.rosettastone.local",
                 port = 7783,
                 user = "kvanacore",
                 password = " ",
                 dbname = "lexia"
                )

# this query is a random sample of 50,000
SUF <- dbGetQuery(AWS,"
select suf.student_id,
		suf.grade_id,
		suf.student_unit_fact_id,
		suf.content_version_id,
        suf.activity_id,
        (select name from alp.activity a where suf.activity_id = a.activity_id) as activity_name,
        ifnull(suf.parent_unit_id, suf.unit_id) standard_unit_id,
        suf.unit_id,
        (select unit_key 
        from alp.activity_unit au 
        where  suf.unit_id = au.unit_id 
			and suf.activity_id = au.activity_id 
            and suf.content_version_id = au.content_version_id) unit_key,
        suf.parent_unit_id,
        suf.instr_unit_id,
        suf.status,
        suf.total_time,
        suf.num_rounds_correct,
        suf.num_rounds_assisted,
        suf.num_rounds_wrong,
        suf.struggling,
        suf.num_instruction_drops,
        sm.streak_all_time,
        start_date_customer,
        suf.completion_date_customer,
        suf.modify_date,
		suf.audio_support
        
 from alp.student_unit_fact suf 
 left join alp.student_metrics sm on suf.student_id = sm.student_id
 inner join (     SELECT 
					student_id
				FROM
					alp.student_unit_fact 
				WHERE
					student_unit_fact_id > 135796296
						AND grade_id BETWEEN 6 AND 12
				GROUP BY student_id
				ORDER BY RAND()
				LIMIT 50000) sample on suf.student_id = sample.student_id
	where suf.student_unit_fact_id >= 135796296
")

write.csv(SUF, "SUF_Data.csv")
colnames(SUF)

SUF <- read.csv("SUF_Data.csv")



archive <- dbConnect(drv = RMySQL::MySQL(),
                 host = "10.250.10.42",
                 port = 3367,
                 user = "lexsupport",
                 password = "doubleup",
                 dbname = "research"
)

core5_student <- dbGetQuery(archive,"select s.*
 from research.2018_Core5_student s
")


#Simpler version
library(RMySQL)
archives <- dbConnect(MySQL(),
                host = "research.db.lexia-dev.com",
                port = 3367,
                user = "lexsupport",
                password = "doubleup")

interim <- dbSendQuery(archives, "select * from research.2018_educator_monthly")
monthly <- fetch(interim)

on.exit(dbDisconnect(db))


Data Cleaning
Subset Data
#basic subset of rows based on criteria
new <- subset(old, old$variable > 4 |  old$variable > 4)

#Subset only a few columns
attr <- attr[4:12]

#Subset rows and only keeping certain columns
new <- subset(old, old$variable > 4 |  old$variable > 4, select=c(var1, var2))

#subset with list
c_perf <- subset(perf, perf$task_id %in% c(A, B, C, D, E)


Merge or Join Data
# merge two data frames by ID
total <- merge(data frameA,data frameB,by="ID")

# join two dataframes using the dplyr package (analog to SQL joins)
analysis <- left_join(pc_perf,attr,by = "task_id")
Rename Variables
# Many options for this. Two are below

#Rename the second column of the cars df as Stopping Distance (ft)
colnames(cars)[2] <-"Stopping Distance (ft)"

#Rename the variable that is currently "dist" of the cars df as Stopping Distance (ft)
cars %>% 
  rename("Stopping Distance (ft)" = dist) %>% 
  colnames()

Count NAs in all columns of a df
#requires dplyr
df %>%
  select(everything()) %>%  
  summarise_all(funs(sum(is.na(.))))
Convert Factor to date 
library(lubridate)
vou19_20$Date <- mdy_hms((vou19_20$StartDate))




Create Percentile Rank Variable
# If you had scores for a dataset and wanted to generate the percentile rank for each observation and store it as a new variable called percentile
df$percentile <- ecdf(df$score)(df$score)





Data Visualization 
Scatter Plot 
#simple
plot(x=df$var, y=df$var, main="Title of Graph", xlab="X Axis Label", ylab="Y Axis Label")

#more elaborate/customizable
ggplot(data, aes(x=v1, y=v2)) +
		geom_point() +
        ggtitle("title")+
        xlab("label") +
        ylab("label") +
        theme_minimal()


ggMarginal(scatter_object, type = "histogram")


Box Plot 
#simple
boxplot(df$var, main ="Title Your Graph", ylab = "Y Axis Label")
CrossTab/Contingency Table
#from package gmodels
CrossTable(x=df$var, y=df$var, chisq=TRUE)
Histogram
#Simple
hist(df$var, main="Title Your Histogram", xlab = "X Axis Label")


#More Elaborate
require(ggplot2)
require(ggExtra)
# DF = dataframe 
# X= Variable to hisogram
# Y= catagorical Variable to be a color detail

ggplot(DF, aes(x=X, fill = as.factor(Y))) + 
               geom_histogram() +
                scale_fill_brewer(palette = "Set2") +
                ggtitle("Main Title")+
                xlab("X axis title") +
                ylab("Count of... title") +   
                labs(fill = "Leg title") +
                theme_minimal()
Bar Graph (count of X)
require(ggplot2)
require(ggExtra)
# DF = dataframe 
# X= Variable to hisogram

# count of a cat variables
ggplot(db, aes(x = x)) +
  geom_bar() +
  ggtitle("Main Title")+
  xlab("X axis title") +
  ylab("Count of... title") +  
  geom_text(stat='count', aes(label=..count..), vjust=-1) +
  coord_cartesian(ylim = c(0, 100001)) +
  theme_minimal()

# bar represent variable value
ggplot(db, aes(x = x, y= y)) +
  geom_col() +
  ggtitle("Main Title")+
  xlab("X axis title") +
  ylab("Count of... title") + 
  geom_text(aes(label=Effect_Size), vjust=-1) +
  theme_minimal()
Correlation matrix visualization
require(corrpolot)
require(Hmisc) 


# correlations for all students regardless of usage of grade
    Corr_data <- bent[, c("list of variables")]
# clean names for 
    colnames(Corr_data_perComplete_MAP) <- c("variables and names are displayed in ")
     
    Corr <- rcorr(as.matrix(Corr_data))

    corrplot(Corr$r,
             type = "lower",
             method =  "color",
             tl.col = "black",
             tl.srt = 360,
             p.mat = Corr$P,
             addCoef.col = "black",
             number.cex = 2,
             tl.cex = 2,
             sig.level = .05)

#lots of additional info on corrplot for the viz here: https://cran.r-project.org/web/packages/corrplot/vignettes/corrplot-intro.html
Statistical Analysis/Tests
Descriptive Statstics 
#simplest six summary stats
summary(df$var)

#best version of this requires the psych package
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
            group = df[,c("Group Variable")])


Multi Level Modeling
require(lmer4) # for modeling 
require(sjPlot) # for tables


# NULL MODEL 
MAP_Mnull  <-  lmer(SPRING_MAP_RIT ~  (1 | School/class_names),
              data = orland,
              na.action = na.omit)
summary(MAP_Mnull)
tab_model(MAP_Mnull)
tab_model(MAP_Mnull,
          title = c("MLM Predicting Spring MAP Scores"),
          pred.labels = c("Intercept"
                         
          )
          ,
          dv.labels = c("NULL Model"
          ),
          CSS = list( 
            css.table = 'font-family: Open Sans'
          ),
          #p.style = "asterisk",
          wrap.labels = 25,
          digits = 2)


# MODEL 1: add pretest
class(orland$FALL_MAP_RIT)
orland$FALL_MAP_RIT_mc <- orland$FALL_MAP_RIT - mean(orland$FALL_MAP_RIT, na.rm = T)
summary(orland$FALL_MAP_RIT_mc)

MAP_M1  <-  lmer(SPRING_MAP_RIT ~ FALL_MAP_RIT_mc + (1 | School/class_names),
                   data = orland,
                   na.action = na.omit)
summary(MAP_M1)
tab_model(MAP_Mnull, MAP_M1)

tab_model(MAP_Mnull,MAP_M1,
          title = c("MLM Predicting Spring MAP Scores"),
          pred.labels = c("Intercept",
                          "Fall MAP RIT (mean centered)"
                          
          )
          ,
          dv.labels = c("NULL Model",
                        "Model 1"
          ),
          CSS = list( 
            css.table = 'font-family: Open Sans'
          ),
          #p.style = "asterisk",
          wrap.labels = 25,
          digits = 2)

# MODEL 2: add treatment
MAP_M2  <-  lmer(SPRING_MAP_RIT ~ 
                   FALL_MAP_RIT_mc +
                   Treatment +
                   (1 | School/class_names),
                 data = orland,
                 na.action = na.omit)
summary(MAP_M2)
tab_model(MAP_Mnull,MAP_M1,MAP_M2,
          title = c("MLM Predicting Spring MAP Scores"),
          pred.labels = c("Intercept",
                          "Fall MAP RIT (mean centered)",
                          "Treatment: Core5"
                          
          )
          ,
          dv.labels = c("NULL Model",
                        "Model 1",
                        "Model 2"
          ),
          CSS = list( 
            css.table = 'font-family: Open Sans'
          ),
          #p.style = "asterisk",
          wrap.labels = 25,
          digits = 2)


# MODEL 3: add grade
MAP_M3  <-  lmer(SPRING_MAP_RIT ~ 
                   FALL_MAP_RIT_mc +
                   Treatment +
                   Grade +
                   (1 | School/class_names),
                 data = orland,
                 na.action = na.omit)
summary(MAP_M3)
tab_model(MAP_Mnull, MAP_M1, MAP_M2, MAP_M3)
tab_model(MAP_Mnull,MAP_M1,MAP_M2,MAP_M3,
          title = c("MLM Predicting Spring MAP Scores"),
          pred.labels = c("Intercept",
                          "Fall MAP RIT (mean centered)",
                          "Treatment: Core5",
                          "Grade 1",
                          "Grade 2",
                          "Grade 3",
                          "Grade 4",
                          "Grade 5"
          )
          ,
          dv.labels = c("NULL Model",
                        "Model 1",
                        "Model 2",
                        "Model 3"
          ),
          CSS = list( 
            css.table = 'font-family: Open Sans'
          ),
          #p.style = "asterisk",
          wrap.labels = 25,
          digits = 2,
          show.aic = T)

# MODEL 4: add interaction bw treatment and grade
MAP_M4  <-  lmer(SPRING_MAP_RIT ~ 
                   FALL_MAP_RIT_mc +
                   Treatment*Grade +
                   (1 | School/class_names),
                 data = orland,
                 na.action = na.omit)
summary(MAP_M4)
tab_model(MAP_Mnull, MAP_M1, MAP_M2, MAP_M3, MAP_M4)
tab_model(MAP_M4)
tab_model(MAP_Mnull,MAP_M1,MAP_M2,MAP_M3,MAP_M4,
          title = c("MLM Predicting Spring MAP Scores - Total Sample"),
          pred.labels = c("Intercept",
                          "Fall MAP RIT (mean centered)",
                          "Treatment: Core5",
                          "Grade 1",
                          "Grade 2",
                          "Grade 3",
                          "Grade 4",
                          "Grade 5",
                          "Treatment X Grade 1",
                          "Treatment X Grade 2",
                          "Treatment X Grade 3",
                          "Treatment X Grade 4",
                          "Treatment X Grade 5"
          )
          ,
          dv.labels = c("NULL Model",
                        "Model 1",
                        "Model 2",
                        "Model 3",
                        "Model 4"
          ),
          CSS = list( 
            css.table = 'font-family: Open Sans'
          ),
          #p.style = "asterisk",
          wrap.labels = 25,
          digits = 2,
          show.aic = T)


# MODEL 5: add Disability
MAP_M5  <-  lmer(SPRING_MAP_RIT ~ 
                   FALL_MAP_RIT_mc +
                   Treatment +
                   Grade +
                   SLD +
                   SLI +
                   DD +
                   AU +
                   OHI +
                   VI +
                   (1 | School/class_names),
                 data = orland,
                 na.action = na.omit)
summary(MAP_M5)
tab_model(MAP_Mnull, MAP_M1, MAP_M2, MAP_M5)
tab_model(MAP_M5)

# MODEL 6: add interaction bw treatment and Disability
MAP_M6  <-  lmer(SPRING_MAP_RIT ~ 
                   FALL_MAP_RIT_mc +
                   Treatment +
                   Grade +
                   Treatment*SLD +
                   Treatment*SLI +
                   Treatment*DD +
                   Treatment*AU +
                   Treatment*OHI +
                   Treatment*VI +
                   (1 | School/class_names),
                 data = orland,
                 na.action = na.omit)
summary(MAP_M6)
tab_model(MAP_M5, MAP_M6)
tab_model(MAP_M5, MAP_M6,
          title = c("MLM Predicting Spring MAP Scores - Total Sample"),
          pred.labels = c("Intercept",
                          "Fall MAP RIT (mean centered)",
                          "Treatment: Core5",
                          "Grade 1",
                          "Grade 2",
                          "Grade 3",
                          "Grade 4",
                          "Grade 5",
                          "Specific Learning Disability",
                          "Speech and Language Impairment",
                          "Developmental Delay",
                          "Autism",
                          "Other Health Impairment",
                          "Visual Imparement",
                          "Treatment X Specific Learning Disability",
                          "Treatment X Speech and Language Impairment",
                          "Treatment X Developmental Delay",
                          "Treatment X Autism",
                          "Treatment X Other Health Impairment",
                          "Treatment X Visual Imparement"
          )
          ,
          dv.labels = c(
                        "Model 5",
                        "Model 6"
          ),
          CSS = list( 
            css.table = 'font-family: Open Sans'
          ),
          #p.style = "asterisk",
          wrap.labels = 25,
          digits = 2,
          show.aic = T)

rm(list=setdiff(ls(), "orland"))

#### Subgroups ####
# IDEA Groups

# Specific Learning Disability
table(orland$SLD)
table(orland$Treatment, orland$SLD)
table(orland$Pullout_Dummy, orland$SLD)
MAP_M_SLD1  <-  lmer(SPRING_MAP_RIT ~ 
                   FALL_MAP_RIT_mc +
                   Treatment +
                   (1 | School/class_names),
                 data = orland[orland$SLD == 1, ],
                 na.action = na.omit)
summary(MAP_M_SLD1)
tab_model(MAP_M_SLD1)


MAP_M_SLD2  <-  lmer(SPRING_MAP_RIT ~ 
                       FALL_MAP_RIT_mc +
                       Treatment +
                       Grade +
                       (1 | School/class_names),
                     data = orland[orland$SLD == 1, ],
                     na.action = na.omit)
summary(MAP_M_SLD2)
tab_model(MAP_M_SLD2)


MAP_M_SLD3  <-  lmer(SPRING_MAP_RIT ~ 
                       FALL_MAP_RIT_mc +
                       Treatment*Grade +
                       (1 | School/class_names),
                     data = orland[orland$SLD == 1, ],
                     na.action = na.omit)
summary(MAP_M_SLD3)
tab_model(MAP_M_SLD1, MAP_M_SLD2, MAP_M_SLD3)


tab_model(MAP_M_SLD1, MAP_M_SLD2, MAP_M_SLD3,
          title = c("MLM Predicting Spring MAP Scores - Specific Learning Disability"),
          pred.labels = c("Intercept",
                          "Fall MAP RIT (mean centered)",
                          "Treatment: Core5",
                          "Grade 1",
                          "Grade 2",
                          "Grade 3",
                          "Grade 4",
                          "Grade 5",
                          "Treatment X Grade 1",
                          "Treatment X Grade 2",
                          "Treatment X Grade 3",
                          "Treatment X Grade 4"
          )
          ,
          dv.labels = c(
                        "Model 1",
                        "Model 2",
                        "Model 3"
          ),
          CSS = list( 
            css.table = 'font-family: Open Sans'
          ),
          #p.style = "asterisk",
          wrap.labels = 25,
          digits = 2,
          show.aic = T)
#### Total Sample ####

# NULL MODEL 
MAP_Mnull  <-  lmer(SPRING_MAP_RIT ~  (1 | School/class_names),
              data = orland,
              na.action = na.omit)
summary(MAP_Mnull)
tab_model(MAP_Mnull)
tab_model(MAP_Mnull,
          title = c("MLM Predicting Spring MAP Scores"),
          pred.labels = c("Intercept"
                         
          )
          ,
          dv.labels = c("NULL Model"
          ),
          CSS = list( 
            css.table = 'font-family: Open Sans'
          ),
          #p.style = "asterisk",
          wrap.labels = 25,
          digits = 2)


# MODEL 1: add pretest
class(orland$FALL_MAP_RIT)
orland$FALL_MAP_RIT_mc <- orland$FALL_MAP_RIT - mean(orland$FALL_MAP_RIT, na.rm = T)
summary(orland$FALL_MAP_RIT_mc)

MAP_M1  <-  lmer(SPRING_MAP_RIT ~ FALL_MAP_RIT_mc + (1 | School/class_names),
                   data = orland,
                   na.action = na.omit)
summary(MAP_M1)
tab_model(MAP_Mnull, MAP_M1)

tab_model(MAP_Mnull,MAP_M1,
          title = c("MLM Predicting Spring MAP Scores"),
          pred.labels = c("Intercept",
                          "Fall MAP RIT (mean centered)"
                          
          )
          ,
          dv.labels = c("NULL Model",
                        "Model 1"
          ),
          CSS = list( 
            css.table = 'font-family: Open Sans'
          ),
          #p.style = "asterisk",
          wrap.labels = 25,
          digits = 2)

# MODEL 2: add treatment
MAP_M2  <-  lmer(SPRING_MAP_RIT ~ 
                   FALL_MAP_RIT_mc +
                   Treatment +
                   (1 | School/class_names),
                 data = orland,
                 na.action = na.omit)
summary(MAP_M2)
tab_model(MAP_Mnull,MAP_M1,MAP_M2,
          title = c("MLM Predicting Spring MAP Scores"),
          pred.labels = c("Intercept",
                          "Fall MAP RIT (mean centered)",
                          "Treatment: Core5"
                          
          )
          ,
          dv.labels = c("NULL Model",
                        "Model 1",
                        "Model 2"
          ),
          CSS = list( 
            css.table = 'font-family: Open Sans'
          ),
          #p.style = "asterisk",
          wrap.labels = 25,
          digits = 2)


# MODEL 3: add grade
MAP_M3  <-  lmer(SPRING_MAP_RIT ~ 
                   FALL_MAP_RIT_mc +
                   Treatment +
                   Grade +
                   (1 | School/class_names),
                 data = orland,
                 na.action = na.omit)
summary(MAP_M3)
tab_model(MAP_Mnull, MAP_M1, MAP_M2, MAP_M3)
tab_model(MAP_Mnull,MAP_M1,MAP_M2,MAP_M3,
          title = c("MLM Predicting Spring MAP Scores"),
          pred.labels = c("Intercept",
                          "Fall MAP RIT (mean centered)",
                          "Treatment: Core5",
                          "Grade 1",
                          "Grade 2",
                          "Grade 3",
                          "Grade 4",
                          "Grade 5"
          )
          ,
          dv.labels = c("NULL Model",
                        "Model 1",
                        "Model 2",
                        "Model 3"
          ),
          CSS = list( 
            css.table = 'font-family: Open Sans'
          ),
          #p.style = "asterisk",
          wrap.labels = 25,
          digits = 2,
          show.aic = T)

# MODEL 4: add interaction bw treatment and grade
MAP_M4  <-  lmer(SPRING_MAP_RIT ~ 
                   FALL_MAP_RIT_mc +
                   Treatment*Grade +
                   (1 | School/class_names),
                 data = orland,
                 na.action = na.omit)
summary(MAP_M4)
tab_model(MAP_Mnull, MAP_M1, MAP_M2, MAP_M3, MAP_M4)
tab_model(MAP_M4)
tab_model(MAP_Mnull,MAP_M1,MAP_M2,MAP_M3,MAP_M4,
          title = c("MLM Predicting Spring MAP Scores - Total Sample"),
          pred.labels = c("Intercept",
                          "Fall MAP RIT (mean centered)",
                          "Treatment: Core5",
                          "Grade 1",
                          "Grade 2",
                          "Grade 3",
                          "Grade 4",
                          "Grade 5",
                          "Treatment X Grade 1",
                          "Treatment X Grade 2",
                          "Treatment X Grade 3",
                          "Treatment X Grade 4",
                          "Treatment X Grade 5"
          )
          ,
          dv.labels = c("NULL Model",
                        "Model 1",
                        "Model 2",
                        "Model 3",
                        "Model 4"
          ),
          CSS = list( 
            css.table = 'font-family: Open Sans'
          ),
          #p.style = "asterisk",
          wrap.labels = 25,
          digits = 2,
          show.aic = T)


# MODEL 5: add Disability
MAP_M5  <-  lmer(SPRING_MAP_RIT ~ 
                   FALL_MAP_RIT_mc +
                   Treatment +
                   Grade +
                   SLD +
                   SLI +
                   DD +
                   AU +
                   OHI +
                   VI +
                   (1 | School/class_names),
                 data = orland,
                 na.action = na.omit)
summary(MAP_M5)
tab_model(MAP_Mnull, MAP_M1, MAP_M2, MAP_M5)
tab_model(MAP_M5)

# MODEL 6: add interaction bw treatment and Disability
MAP_M6  <-  lmer(SPRING_MAP_RIT ~ 
                   FALL_MAP_RIT_mc +
                   Treatment +
                   Grade +
                   Treatment*SLD +
                   Treatment*SLI +
                   Treatment*DD +
                   Treatment*AU +
                   Treatment*OHI +
                   Treatment*VI +
                   (1 | School/class_names),
                 data = orland,
                 na.action = na.omit)
summary(MAP_M6)
tab_model(MAP_M5, MAP_M6)
tab_model(MAP_M5, MAP_M6,
          title = c("MLM Predicting Spring MAP Scores - Total Sample"),
          pred.labels = c("Intercept",
                          "Fall MAP RIT (mean centered)",
                          "Treatment: Core5",
                          "Grade 1",
                          "Grade 2",
                          "Grade 3",
                          "Grade 4",
                          "Grade 5",
                          "Specific Learning Disability",
                          "Speech and Language Impairment",
                          "Developmental Delay",
                          "Autism",
                          "Other Health Impairment",
                          "Visual Imparement",
                          "Treatment X Specific Learning Disability",
                          "Treatment X Speech and Language Impairment",
                          "Treatment X Developmental Delay",
                          "Treatment X Autism",
                          "Treatment X Other Health Impairment",
                          "Treatment X Visual Imparement"
          )
          ,
          dv.labels = c(
                        "Model 5",
                        "Model 6"
          ),
          CSS = list( 
            css.table = 'font-family: Open Sans'
          ),
          #p.style = "asterisk",
          wrap.labels = 25,
          digits = 2,
          show.aic = T)

rm(list=setdiff(ls(), "orland"))

#### Subgroups ####
# IDEA Groups

# Specific Learning Disability
table(orland$SLD)
table(orland$Treatment, orland$SLD)
table(orland$Pullout_Dummy, orland$SLD)
MAP_M_SLD1  <-  lmer(SPRING_MAP_RIT ~ 
                   FALL_MAP_RIT_mc +
                   Treatment +
                   (1 | School/class_names),
                 data = orland[orland$SLD == 1, ],
                 na.action = na.omit)
summary(MAP_M_SLD1)
tab_model(MAP_M_SLD1)


MAP_M_SLD2  <-  lmer(SPRING_MAP_RIT ~ 
                       FALL_MAP_RIT_mc +
                       Treatment +
                       Grade +
                       (1 | School/class_names),
                     data = orland[orland$SLD == 1, ],
                     na.action = na.omit)
summary(MAP_M_SLD2)
tab_model(MAP_M_SLD2)


MAP_M_SLD3  <-  lmer(SPRING_MAP_RIT ~ 
                       FALL_MAP_RIT_mc +
                       Treatment*Grade +
                       (1 | School/class_names),
                     data = orland[orland$SLD == 1, ],
                     na.action = na.omit)
summary(MAP_M_SLD3)
tab_model(MAP_M_SLD1, MAP_M_SLD2, MAP_M_SLD3)


tab_model(MAP_M_SLD1, MAP_M_SLD2, MAP_M_SLD3,
          title = c("MLM Predicting Spring MAP Scores - Specific Learning Disability"),
          pred.labels = c("Intercept",
                          "Fall MAP RIT (mean centered)",
                          "Treatment: Core5",
                          "Grade 1",
                          "Grade 2",
                          "Grade 3",
                          "Grade 4",
                          "Grade 5",
                          "Treatment X Grade 1",
                          "Treatment X Grade 2",
                          "Treatment X Grade 3",
                          "Treatment X Grade 4"
          )
          ,
          dv.labels = c(
                        "Model 1",
                        "Model 2",
                        "Model 3"
          ),
          CSS = list( 
            css.table = 'font-family: Open Sans'
          ),
          #p.style = "asterisk",
          wrap.labels = 25,
          digits = 2,
          show.aic = T)







K-Means 
#### K- Means Clustering #####


### Isolate variables ###
clusterdata_wID <- school[, c("school_id.x",
                         "sch_avg_rsp",
                         "sch_avg_weeks_of_use",
                         "sch_sdev_weeks_of_use",
                         "pup_users_saturation"
                         )]
clusterdata_wID <- clusterdata_wID[ which(complete.cases(clusterdata_wID) == T), ] # remove cases with missing data

clusterdata <- school[, c(
                          "sch_avg_rsp",
                          "sch_avg_weeks_of_use",
                          "sch_sdev_weeks_of_use",
                          "pup_users_saturation"
)]

clusterdata <- clusterdata[ which(complete.cases(clusterdata) == T), ] # remove cases with missing data

# convert everything to numric
clusterdata <- data.frame(lapply(clusterdata, function(x) as.numeric(as.character(x))))
#standardize Scores
clusterdata <-   psycho::standardize(clusterdata)


### clustering ###
#estsimate optimal number of clusters -> 3 or 4
fviz_nbclust(clusterdata, kmeans, method = "silhouette")+
  geom_vline(xintercept = 3, linetype = 2)

clusters <- kmeans(clusterdata, 3)
clusterdata$cluster3 <- clusters$cluster
clusters <- kmeans(clusterdata, 4)
clusterdata$cluster4 <- clusters$cluster
clusterdata_wID$cluster4 <- clusters$cluster



### Name Clusters ####
clusterdata_wID$cluster_names <- ifelse(clusterdata_wID$cluster4 == 1, "Low Perfoming/Low Usage",
                                    ifelse(clusterdata_wID$cluster4 == 2, "High Perfoming/Low Usage",
                                           ifelse(clusterdata_wID$cluster4 == 3, "School Wide",
                                                  "Intervention")))
clusterdata_wID$cluster_names <- factor(clusterdata_wID$cluster_names, levels = c("Low Perfoming/Low Usage",
                                                                                  "High Perfoming/Low Usage",
                                                                                  "Intervention",
                                                                                  "School Wide"))
table(clusterdata_wID$cluster_names, clusterdata_wID$cluster4)
colnames(clusterdata_wID)

###### Create boxplots for Clusters ####
p1<-ggplot(clusterdata_wID, aes(y=sch_avg_rsp, x=as.factor(cluster_names), color =cluster_names )) +
  () +
  ggtitle("Average Reading Success Probability")+
  xlab("Implementation ") +
  ylab("School Avg RSPs") +   
  theme_minimal() +
  scale_color_discrete(name="Implementation Type")
        get_legend<-function(myggplot){
          tmp <- ggplot_gtable(ggplot_build(myggplot))
          leg <- which(sapply(tmp$grobs, function(x) x$name) == "guide-box")
          legend <- tmp$grobs[[leg]]
          return(legend)
        }

leg <- get_legend(p1)
 p1<-p1+ theme(legend.position="none",
               axis.title.x=element_blank(),
               axis.text.x=element_blank(),
               axis.ticks.x=element_blank())
p2<-ggplot(clusterdata_wID, aes(y=sch_avg_weeks_of_use, x=as.factor(cluster_names), color =cluster_names )) +
  geom_boxplot() +
  ggtitle("Average Weeks of Use")+
  xlab("Implementation") +
  ylab("Avg Weeks of Us") +   
  theme_minimal()+
  theme(legend.position="none",
        axis.title.x=element_blank(),
        axis.text.x=element_blank(),
        axis.ticks.x=element_blank())
p3<-ggplot(clusterdata_wID, aes(y=sch_sdev_weeks_of_use, x=as.factor(cluster_names), color =cluster_names )) +
  geom_boxplot()+
  ggtitle("Varaince Weeks of Use")+
  xlab("Implementation") +
  ylab("Stand Dev of Weeks of Us") +   
  theme_minimal()+ 
  theme(legend.position="none",
        axis.title.x=element_blank(),
        axis.text.x=element_blank(),
        axis.ticks.x=element_blank())

p4<-ggplot(clusterdata_wID, aes(y=pup_users_saturation, x=as.factor(cluster_names), color =cluster_names )) +
  geom_boxplot() +
  ggtitle("PowerUp Saturation")+
  xlab("Implementation") +
  ylab("% School Using Powerup") +
  theme_minimal() +
  theme(legend.position="none",
        axis.title.x=element_blank(),
        axis.text.x=element_blank(),
        axis.ticks.x=element_blank())



grid.arrange(p1,p2,p4,leg,
             top =textGrob("PowerUp Implementation Types",gp=gpar(fontsize=20,font=1)) ,
             nrow=2)
# add culsters back to school Data frame
clusterdata_wID <- clusterdata_wID[,c("")]




 