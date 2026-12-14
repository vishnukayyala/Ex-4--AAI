<H3>NAME : VISHNU KM </H3>
<H3>REGISTER NO.: 212223240185</H3>
<H3>EX. NO.4</H3>
<H3>DATE:23.11.2026</H3>
<H1 ALIGN =CENTER> Implementation of Hidden Markov Model</H1>

## Aim: 
Construct a Python code to find the sequence of hidden states by the known sequence of observances using Hidden Markov Model. Consider two hidden states Sunny and Rainy with observable states,happy and sad.

## Algorithm:

Step 1:Define the transition matrix, which specifies the probability of transitioning from  one hidden state to another.<br>
Step 2:Define the emission matrix, which specifies the probability of observing each possible observation given each hidden state.<br>
Step 3:Define the initial probabilities, which specify the probability of starting in each possible hidden state.<br>
Step 4:Define the observed sequence, which is the sequence of observations need to  be analyzed.<br>
Step 5:Initialize the alpha matrix with zeros, where each row represents a time step and each column represents a possible hidden state.<br>
Step 6:Calculate the first row of the alpha matrix by multiplying the initial  probabilities by the emission probabilities for the first observation.<br>
Step 7:Loop through the rest of the observed sequence and calculate the rest of the alpha matrix by multiplying the emission probabilities by the sum of the product of 
       the previous row of the alpha matrix and the corresponding row of the transition matrix.<br>
Step 8:Calculate the probability of the observed sequence by summing the last row of the alpha matrix.<br>
Step 9:Find the most likely sequence of hidden states by selecting the hidden state with the highest probability at each time step based on the alpha matrix.<br>

## Program:
```
#EXPERIMENT-4:HMMs-Hidden Markov Models
import numpy as np
prior_probs=np.array([0.5,0.1,0.4])
transition_probs=np.array([[0.5,0.3,0.2],[0.4,0.2,0.4],[0.0,0.3,0.7]])
emission_probs=np.array([[0.1,0.9],[0.4,0.6],[0.8,0.2]])
#0-->HAPPY
#1-->SAD
#transitionprobs-->0-->rainy,1-->cloudy,2--->sunny
observationseq=[0,1,0,1]
alpha=np.zeros((len(observationseq),len(prior_probs)))
alpha[0,:]=prior_probs*emission_probs[:,observationseq[0]]
for i in range(1,len(observationseq)):
    for j in range(len(prior_probs)):
        alpha[i,j]=emission_probs[j,observationseq[i]]*np.sum(alpha[i-1:]*transition_probs[:,j])
print(alpha)
max_likelihood_seq=[]
for i in range(len(observationseq)):
    t=np.argmax(alpha[i])
    if t==0:
        max_likelihood_seq.append("Rainy")
    elif t==1:
        max_likelihood_seq.append("Cloudy")
    elif t==2:
        max_likelihood_seq.append("Sunny")
print(max_likelihood_seq)

```

## Output:
<img width="262" height="78" alt="image" src="https://github.com/user-attachments/assets/643f5aa9-91ed-4752-8e10-e10a93e6e75c" />

## Result:
Thus Hidden Markov Model is implemented using python.

