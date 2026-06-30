# The 10 Most Important Computer Science Papers

by Pranav Pandey

1. Alan Turing — On Computable Numbers (1936)

Link: https://www.cs.virginia.edu/~robins/Turing_Paper_1936.pdf

This paper invented the concept of computation. Alan Turing defined what “computable numbers” are as “real numbers whose decimal expansions can be calculated by finite means”. Turing proposed an imaginary machine that showed the limits of computation, now called the Turing Machine.

Turing used this machine to answer the Entscheidungsproblem, or "decision problem", which was proposed by David Hilbert. THe problem proposed by Hilbert was that can there be a mechanical procedure that determines whether any mathematical statement is true or false? Turing showed that the Entscheidungsproblem has no solution. There are some problems a machine can never solve. This set the limits of computation and defined the fundamentals of a computer before one really existed.

2. Claude Shannon — A Mathematical Theory of Communication (1948)

Link: https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf

This paper defined what information really is. Claude Shannon had the important insight that the meaning of a message as it passed from origin A to destination B really didn’t matter. What mattered was that the message remained the exact same as it went from A to B.

Shannon introduced the bit (binary digit), which would make one decision. Yes or no. 1 or 0. He introduced entropy as a measure of error in information. He also proved the maximum rate for which information can be transferred over an occupied or noisy channel.

3. Frank Rosenblatt — The Perceptron (1958)

Link: https://bpb-us-e2.wpmucdn.com/websites.umass.edu/dist/a/27637/files/2016/03/rosenblatt-1957.pdf

Frank Rosenblatt was answering the question, can machines learn? He proposed the answer that yes, machines can learn. He designed the perceptron to show that information is stored in the brain and other networks as connections, not as images. 

A perceptron is one artificial neuron. It assigned weights, summed them, and outputted 1 or 0 based on if the sum crossed a threshold. Rosenblatt proved that perceptrons could learn under certain conditions, and this created much excitement.  	

4. Minsky & Papert — Perceptrons (1969)

Link: https://rodsmith.nz/wp-content/uploads/Minsky-and-Papert-Perceptrons.pdf

Minsky and Papert published a very thorough analysis of what perceptrons could and couldn’t do. They showed that a single perceptron could only solve problems that were linearly separable. Yes or no, 1 or 0. They also showed that many perceptrons can be trained for real world problems, but no one knew how to do this at the time. This froze funding and started 
the first “AI winter”.

5. Leslie Lamport — Time, Clocks, and the Ordering of Events (1978)

Link: https://lamport.azurewebsites.net/pubs/time-clocks.pdf

Lamport dealt with the problem of one event happening before another in a distributed system. In a distributed system, it is impossible to say which event occurred first, even if both have a synced clock. He created a system in which logical clocks were introduced. If A causes B, A came before B. This created distributed systems in which clocks were not used, but they communicated through messages using logical clocks.

6. Rumelhart, Hinton & Williams — Backpropagation (1986)

Link: https://www.cnbc.cmu.edu/~plaut/papers/pdf/PlautNowlanHinton86TR.backprop.pdf

This solved the problem that Minsky and Papert’s paper left. They would ask a network a question and calculate the error of the answer, and send it back through the network. It would adjust the weights based on how much each weight contributed to the error. 

This resurrected the neural networks, and showed that multi layer networks trained with back propagation could learn internal representations, hidden layers that captured meaningful structure in some data. This training method is behind many AI models today.

7. Brin & Page — The Anatomy of a Large-Scale Hypertextual Web Search Engine (1998)

Link: https://snap.stanford.edu/class/cs224w-readings/Brin98Anatomy.pdf

This paper introduced Google. It used hypertext structure, and ranked pages based on how many people visited it and mentioned it, not its information. This model made Google searches more safe from manipulation. 

This made Google a very good database to train AI.

8. Krizhevsky, Sutskever & Hinton — AlexNet (2012)

Link: https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf

AlexNet won the ImageNet Large Scale Visual Recognition Challenge 2012 by a large margin, beating the previous winner by 10%. It had 60 million parameters and 650,000 neurons. Lots of data + GPUs + Deep Networks made this possible. Showed backpropagation working at a larger scale, leading to larger and larger networks.

9. Vaswani et al. — Attention Is All You Need (2017)

Link: https://proceedings.neurips.cc/paper_files/paper/2017/file/3f5ee243547dee91fbd053c1c4a845aa-Paper.pdf

AlexNet showed that deep networks worked for images, but RNNs were still the leaders in other categories. This paper introduced the transformer, which scored words in sentences and assigned them weights, going through sentences at a time. This made networks take much less time to train, making them much more efficient. The transformer assigned tokens to every word and self-attention made it so that the transformer could identify relationships and links despite the distance between the words. This structure led to every large language model today.

10. Brown et al. — Language Models are Few-Shot Learners (2020)

Link: https://proceedings.neurips.cc/paper/2020/file/1457c0d6bfcb4967418bfb8ac142f64a-Paper.pdf

This paper introduced GPT-3. It had 175 billion parameters, which predicted future values based on past values. It showed that LLMs could perform many tasks based on context learning, just by learning from a few examples. Few shot prompting performed better and better than zero shot prompting. Few shot prompting provided examples, while zero shot prompting did not. It showed that as models become larger, they get stronger in context learning abilities. This 175 billion parameter network became the foundation for many AI models today.

Ref: https://youtu.be/ML3q7Ok4hJg?is=u1l39Z9C6A-xOunO
