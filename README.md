Download Link: https://assignmentchef.com/product/SOLVED-MAST90083-Computation

<p></p>
<p>
	<strong><span>MAST90083: Computational Statistics and Data Science</span></strong>
</p>
<p>
	<strong><span>Assignment 2</span></strong>
</p>
<p>
	Weight: 15%
</p>
<p>
	Some details about Question 1 and 2
</p>
<p>
	<span>For both questions, use library ”HRW” that contains the ”WarsawApts” dataset. The sym-</span><br>
<span>bol n represents length of the variables for the given dataset (WarsawApts), and a bold 1</span><br>
<span>represents vector of ones. The mean squared error (MSE) is a normalized version of residual</span><br>
<span>sum of squares (RSS) and is given as MSE=RSS/n.</span><br>
<span>Notations</span><br>
<span>Throughout this assignment, small letter represents a value, small letter attached with a</span><br>
<span>subscript. represents an entry of a vector, small bold letter represents a vector, and capital</span><br>
<span>bold letter represents a matrix.</span><br>
<span>Question 1: Splines</span><br>
<span>The aim of this question is to learn how to code linear spline basis in order to approximate a</span><br>
<span>non-linear dataset via penalized spline regression (PSR). For PSR, a Cholesky decomposition</span><br>
<span>(CD) and singular value decomposition (SVD) approach can be used, but for this task the</span><br>
<span>regression based approach will be adopted, and any solution based on CD and SVD will not</span><br>
<span>be accepted. All the questions here are connected and must be attempted sequentially.</span><br>
<span>1. Store construction.date variable from WarsawApts in x and areaPerMzloty in y.</span><br>
<span>Generate 20 different location of knots and store them in vector k (ki corresponds</span><br>
<span>to i-th value of k, i = 1, ..., 20) using quantile (ref: Tutorial 5 Question 2) function.</span><br>
<span>To accomplish this task, you need a numeric vector of probabilities of length 22 that</span><br>
<span>can be generated using seq(0,1,length=22), however extreme values of 0 and 1 should</span><br>
<span>be excluded from this function in order to match the knots and the samples in x (x-</span><br>
<span>intercepts).</span><br>
<span>2. Using these knot locations now generate a Z matrix containing 20 linear spline basis</span><br>
<span>functions constructed using (x − ki)+. Also plot this matrix by limiting the range of</span><br>
<span>y-axis between -1 and 2 as shown in Figure 1a.</span><br>
<span>3. Using the vector of ones, x, and Z, construct a C matrix of size n × 22 (ref: lecture</span><br>
<span>slide 18 of the spline regression). Also, generate a D matrix of size 22× 22 consisting</span><br>
<span>of ones on the diagonal entries and zeros elsewhere except the first two entries (ref:</span><br>
<span>lecture slide 30 of the spline regression). Then, 100 values of tuning parameter (λ)</span><br>
<span>Figure 1: Spline basis and fitted curve</span><br>
<span>selected from 0 to 50 as seq(0,50,length=100) are used to estimate the fitted curves</span><br>
<span>using penalized spline regression.</span><br>
<span>4. Now, compute the RSS errors, degrees of freedom, and generalized cross validation</span><br>
<span>(GCV) associated with 100 tuning parameters.</span><br>
<span>5. For λ corresponding to minimum GCV, overlay the true plot with a fit of y as shown</span><br>
<span>in Figure 1b. As you can see from the plot that with 20 linear spline basis the fitted</span><br>
<span>curve looks a bit too linear and might not be a good fit. Lets increase the number</span><br>
<span>of basis to 60 and obtain Figure 1c (similar to 1a) and 1d (similar to 1b). Were the</span><br>
<span>results improved by increasing the number of basis? Compute the MSE to justify the</span><br>
<span>improvement/deterioration.</span><br>
<span>Question 2: Non-parametric Regression</span><br>
<span>The aim of this question is to learn how to code kernel regression using different kernels. Here,</span><br>
<span>question 2.1 and 2.2 are connected and must be attempted sequentially, whereas question</span><br>
<span>2.3, 2.4, and 2.5 are connected and must be attempted sequentially</span><br>
<span>1. Using 6 values of k selected from 3 to 23, write an R code for k-nearest-neighbor (NN)</span><br>
<span>averaging. You can do this by firstly estimating the absolute difference between the</span><br>
<span>current sample xi and the vector x as d = |xi1−x|, and secondly using d to find those</span><br>
<span>indices that correspond to its k smallest values. These indices are the indices of the k</span><br>
<span>NNs to the current xi. Use these indices to select the corresponding entries from the</span><br>
<span>data vector y and take their mean as your i-th estimate yˆi.</span><br>
<span>2. For each case of k, generate a figure illustrating a fitted vector yˆ on the true vector y (6</span><br>
<span>sub-figures in total, must be plotted in a single figure using 3×2 subplots), and compute</span><br>
<span>the MSE. For which case did you find the minimum MSE? In terms of MSE, what can</span><br>
<span>be said regarding the fitting comparison between k-NN and linear spline basis?</span><br>
<span>3. Using slide 13 of the kernel regression lecture, write a single function to accommodate</span><br>
<span>all 6 kernels. This function must be capable of returning 6 values, where each value</span><br>
<span>corresponds to the output value of a single kernel.</span><br>
<span>Figure 2: Cameraman picture and its density plot</span><br>
<span>4. Keeping the bandwidth fixed at h = 2 and using formula fˆ(xi) =</span><br>
<span>∑n</span><br>
<span>j=1Kh(xi,xj)yj∑n</span><br>
<span>j=1Kh(xi,xj)</span><br>
<span>,</span><br>
<span>(where {j = 1, ..., n}) code 6 kernel regression based fits for y by using 6 kernels from</span><br>
<span>the previous question ( To elaborate, for each sample xi and xj, six different kernel</span><br>
<span>values must be obtained in a single go to eventually generate six estimated values of</span><br>
<span>the i-th fit fˆ(xi), where fˆ(xi) is a vector and has 6 entries).</span><br>
<span>5. For each of the six kernels, generate a figure illustrating a fitted vector fˆ(x) on the true</span><br>
<span>vector y (6 sub-figures in total, must be plotted in a single figure using 3× 2 subplots).</span><br>
<span>Also, for each kernel estimate the MSE. For which kernel, the MSE is found to be</span><br>
<span>minimum?</span><br>
<span>Question 3: Expectation-Maximization</span><br>
<span>For this question, you are not allowed to use R’s built in function for the expectation-</span><br>
<span>maximization (EM) algorithm. You have already learnt how to code EM algorithm for</span><br>
<span>a gaussian mixture consisting of two probability density functions (pdfs), where both had</span><br>
<span>same standard deviation. Here, you will extend that algorithm to three cases, where all three</span><br>
<span>having different standard deviations.</span><br>
<span>1. In order to load relevant libraries and the provided image that is needed for the subse-</span><br>
<span>quent questions, use the following code</span><br>
<span>l i b r a r y (” p l o t . matrix ”)</span><br>
<span>l i b r a r y (”png”)</span><br>
<span>l i b r a r y (” f i e l d s ”)</span><br>
<span>I &lt;= readPNG(”D:/ Code f i l e s /CM. png”)</span><br>
<span>I=I [ , , 1 ]</span><br>
<span>I=t ( apply ( I , 2 , rev ) )</span><br>
<span>par (mfrow=c (2 , 1 ) )</span><br>
<span>image ( I , c o l = gray ( ( 0 : 2 5 5 ) /255 ) )</span><br>
<span>p l o t ( dens i ty ( I ) )</span><br>
<span>2. The above code will generate figure 2 and as you can see from the density plot of the</span><br>
<span>cameraman picture (Figure 2b) that it is a mixture of three Gaussian distributions with</span><br>
<span>different standard deviations for each. Therefore, extend the EM algorithm so that it</span><br>
<span>can estimate parameters for these three pdfs. You may consider reshaping the image</span><br>
<span>data matrix I to one dimensional vector before applying your algorithm.</span><br>
<span>Figure 3: Cameraman picture labeling</span><br>
<span>3. You must terminate the algorithm when the stopping criteria (ej − ej−1) becomes less</span><br>
<span>than 10−6, where ej =</span><br>
<span>∑3</span><br>
<span>i=1(mi −m∗i ) +</span><br>
<span>∑</span><br>
<span>(ci − c∗i ). Here, ej and ej−1 correspond to</span><br>
<span>the values from the current and previous iteration, respectively. Furthermore, mi and</span><br>
<span>ci represent i-th mean and standard deviation from the current iteration, respectively,</span><br>
<span>whereas m∗i and c</span><br>
<span>∗</span><br>
<span>i represent i-th mean and standard deviation from the previous it-</span><br>
<span>eration. Also, use command ”print(round(c(m, c, p),4))” to print all 9 values in each</span><br>
<span>iteration, where pi (the i-th entry of vector p) is a mixing probability for the i-th distri-</span><br>
<span>bution and denoted as πˆ in the lecture slide 24 of the missing data and EM algorithm.</span><br>
<span>4. Using the results of EM algorithm, label the image pixels by using i) each pixel’s pdf</span><br>
<span>estimation (you must be able to read the assignment value from figure 3a, you may</span><br>
<span>want to use ”dnorm” function for this part), and ii) posterior pdfs multiplied with their</span><br>
<span>mean.</span><br>
<span>5. Plot both images obtained from the last question, and compare the results with Figure</span><br>
<span>3. You must obtain an exact match. You may want to use function ”image.plot” for</span><br>
<span>better visualization.</span><span></span>
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>

Contact Email: Contact@assignmentchef.com