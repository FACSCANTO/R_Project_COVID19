head(mtcars, 10)

mtcars[1:10,]

names(mtcars)

mtcars$cyl <- as.factor(mtcars$cyl)

mtcars

class(mtcars$cyl)

# Ordena el data frame por la variable mpg (millas por galón), de mayor a menor.

order(mtcars$cyl)

mtcars

desc(mtcars$cyl)

mtcars[order(mtcars$cyl),]

mtcars[order(mtcars[,2]),]

mtcars[order(mtcars[,2]),]

mean(mtcars$hp)
median(mtcars$hp)
sd(mtcars$hp)

stats <- c(mean(mtcars$hp),median(mtcars$hp),sd(mtcars$hp))

for(i in mtcars[,3:4]){
  print(mean(i, na.rm = TRUE))
}

max(mtcars$wt)
min(mtcars$wt)

summary(mtcars)

names <- c("A","B","C","D","E","F","G","H","I","J")
col_1 <- c(round(runif(10, 0, 22)))
col_2 <- c(round(runif(10, 5, 70)))
col_3 <- c(round(runif(10, 30, 300)))
col_4 <- c(round(runif(10, 100, 120)))

df <- data.frame(names, col_1, col_2, col_3, col_4)

View(df)

for(i in df[,2:5]){print(mean(i))}

for(i in df[,2:5]){for(u in i){if(u > 50){print(paste("NA"))} else {print(paste(u))}}}

resultados <- c()

install.packages("devtools")
library(devtools)

install.packages("dplyr")
install.packages("ggplot2")
install.packages("shiny")
install_github("StatsWithR/statsr")

install.packages("devtools")

install.packages("dplyr")

install.packages("rmarkdown")

install.packages("ggplot2")

install.packages("broom")

install.packages("gridExtra")

install.packages("shiny")

install.packages("cubature")

install.packages("tidyr")

library(devtools)

install_github("StatsWithR/statsr")

library(statsr)
library(dplyr)
library(ggplot2)


?nycflights

glimpse(nycflights)

names(nycflights)

str(nycflights)

ggplot(data = nycflights, aes(x = dep_delay)) +
  geom_histogram(binwidth = 1)
