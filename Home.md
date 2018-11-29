Welcome to the CumulativeSumInHive wiki!

####################Data in Table##################

(monthss, gmv)
(1,100),
(2,200),
(3,300),
(4,400),
(5,500),
(6,600),
(7,700)

######################QUERY#####################

SELECT c.monthss,
SUM(c.gmv) OVER(ORDER BY c.monthss ASC
             rows unbounded preceding)
FROM user_ksaini.cumul c

##################Result#######################

	c.monthss	sum_window_0
	1	        100
	2	        300
	3	        600
	4       	1000
	5       	1500
	6	        2100
	7       	2800

#####################END##################