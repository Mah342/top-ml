# Top 8 ML Algorithms - Voiceover Script

**Video Title:** "8 Algorithms That Power ALL of Machine Learning"
**Target Duration:** ~12-15 minutes
**Tone:** Confident, curious, 3Blue1Brown meets Veritasium. No filler. Every sentence earns its place.

---

## INTRO / HOOK (index.html grid)
**[SCENE: Dark grid with 8 glowing locked cards]**
**Duration: ~45s**

Every self-driving car, every recommendation you get on Netflix, every spam filter protecting your inbox... they all come down to a handful of algorithms.

[PAUSE: 1.5s]

Just eight.

[PAUSE: 1s]

And today, I'm going to break every single one of them open. No jargon walls. No hand-waving. By the end of this video, you'll actually understand what's happening under the hood of machine learning.

[EMPHASIS] These are the 8 algorithms that power ALL of modern ML.

Let's unlock the first one.

---

## 01 - LINEAR REGRESSION (linear-regression.html)
**Duration: ~1:30**

**[SCENE: Title entrance]**
Linear Regression. The granddaddy of them all.

**[SCENE: Data points appearing on scatter plot]**
Imagine you have data. House sizes on one axis, prices on the other. Every dot is a real house that sold.

The question is simple: if I give you a NEW house size... can you predict the price?

**[SCENE: Line fitting animation - line sweeping through angles]**
Linear regression says: "Let me draw a line through this data." But not just ANY line.

[PAUSE: 1s]

Watch. This line is too steep. This one's too flat. This one completely misses the pattern.

**[SCENE: Line settles on best fit, residuals appear]**
The BEST line is the one that minimizes these red gaps -- the distance between each point and the line. These gaps are called residuals.

**[SCENE: Equation display]**
And the equation? Beautifully simple. y equals m x plus b. A slope, and an intercept. That's it. That's the entire model.

**[SCENE: Loss curve + gradient descent]**
But HOW does it find the best line? It uses something called gradient descent. Think of it like dropping a ball on a hill. The ball rolls downhill, taking smaller and smaller steps, until it reaches the bottom -- the minimum error.

[EMPHASIS] That "ball rolling downhill" idea? It's the same trick behind almost EVERY algorithm in this video. Remember it.

---

## 02 - LOGISTIC REGRESSION (logistic-regression.html)
**Duration: ~1:30**

**[SCENE: Title entrance]**
Logistic Regression. Don't let the name fool you -- this isn't really about regression.

**[SCENE: Binary classification - two groups]**
New problem. You're a bank. You need to decide: does this person get a loan or not? Pass or fail. Yes or no. The answer is binary.

**[SCENE: Linear line failing - going beyond 0 and 1]**
So you try drawing a straight line through the data... and immediately, you have a problem. The line gives you values like negative 0.3 or 1.7.

[EMPHASIS] That doesn't make sense. You can't have a negative 30% chance of something.

**[SCENE: Sigmoid function drawing itself]**
Enter the sigmoid function. This beautiful S-curve takes ANY number and squashes it between 0 and 1. Always.

The formula looks intimidating, but all it's saying is: "Give me a number, and I'll give you a probability."

**[SCENE: Decision boundary with sliding threshold]**
Now you set a threshold. Usually 0.5. Everything above? Class 1. Everything below? Class 0. And that threshold line? That's your decision boundary.

**[SCENE: Probability visualization]**
A student who studies 1 hour? 2% chance of passing. 5 hours? 73%. 8 hours? 98%.

[PAUSE: 1s]

Same math. Completely different power.

---

## 03 - DECISION TREE (decision-tree.html)
**Duration: ~1:30**

**[SCENE: Title entrance]**
Decision Trees. This one thinks the way YOU think.

**[SCENE: Simple question tree growing]**
Is it sunny? Yes? Then is it windy? No? Go hiking.

That's literally it. A decision tree is just a flowchart. A series of yes-or-no questions that splits your data until you reach an answer.

**[SCENE: 2D scatter plot with split lines appearing]**
But here's where it gets clever. The algorithm looks at ALL possible ways to split the data... and picks the one that creates the cleanest separation.

Watch -- this vertical line separates most of the reds from the greens. Then within each half, another split cleans it up further.

**[SCENE: Full tree with data flowing through]**
The result is a tree. Each node asks a question. Each branch is an answer. And the leaves at the bottom are your predictions.

**[SCENE: Information gain - entropy bars]**
How does it decide which question to ask first? Information gain. It measures the chaos -- the entropy -- before and after each split. The split that reduces chaos the most? That goes at the top.

**[SCENE: Prediction path lighting up]**
And predicting? You just follow the path. Age 25, income 60K, credit score 750... approved.

[EMPHASIS] The beauty of decision trees is that you can actually explain WHY it made a decision. Try doing that with a neural network.

---

## 04 - RANDOM FOREST (random-forest.html)
**Duration: ~1:20**

**[SCENE: Title entrance]**
Random Forest. What happens when one tree isn't enough.

**[SCENE: Single tree failing - overfitting]**
Here's the problem with decision trees. A single tree memorizes the training data too well. It overfits. It's like a student who memorizes every answer but can't solve a new problem.

**[SCENE: Many trees growing side by side]**
The fix? Don't use one tree. Use hundreds.

[PAUSE: 1s]

Each tree is slightly different. Each one sees a slightly different random sample of the data.

**[SCENE: Bootstrap sampling animation]**
This is called bootstrap sampling. You pick data points randomly, and some points get picked twice. It sounds messy... but it's genius. Every tree gets a unique perspective.

**[SCENE: Voting mechanism - arrows converging]**
When it's time to predict, every tree gets a vote.

[EMPHASIS] The magic is in the vote. One tree might be wrong. But when hundreds of trees vote together? The errors cancel out.

**[SCENE: Accuracy comparison bars]**
Single tree: 72% accuracy. Random forest: 95%.

That's the power of ensembles. Many weak learners combining into one strong model.

---

## PATTERN INTERRUPT
**[SCENE: Back to index.html grid, first 4 cards now "unlocked"/glowing brighter]**
**Duration: ~15s**

Four down. Four to go.

[PAUSE: 1s]

Now it gets interesting. The next four algorithms think about data in completely different ways. Distances. Margins. Clusters. And... brains.

---

## 05 - K-NEAREST NEIGHBORS (knn.html)
**Duration: ~1:20**

**[SCENE: Title entrance]**
K-Nearest Neighbors. The algorithm that says: "You are who your neighbors are."

**[SCENE: Scatter plot with two classes]**
Two classes of data points. Orange and blue. You've seen this before.

**[SCENE: New query point arrives with pulsing glow]**
Now a new point shows up. It doesn't belong to either class yet.

**[SCENE: Expanding circle, connecting to 3 nearest neighbors]**
KNN doesn't build a model. It doesn't learn anything. It literally just looks at the K nearest data points and takes a vote.

K equals 3? Find the 3 closest points. Two are orange, one is blue? New point is orange.

**[SCENE: Voting panel]**
That's it. No training phase. No equations. Just: "Who's nearby?"

**[SCENE: K value comparison - K=1, 5, 15]**
But K matters. A lot. K equals 1 gives you a jagged, noisy boundary -- every single point matters. K equals 15? Too smooth. You've lost all the detail.

The sweet spot is somewhere in between.

**[SCENE: Distance formula]**
And "nearest" just means Euclidean distance. The straight-line distance you learned in middle school. d equals the square root of x2 minus x1 squared, plus y2 minus y1 squared.

[EMPHASIS] Sometimes the simplest ideas are the most powerful.

---

## 06 - SUPPORT VECTOR MACHINE (svm.html)
**Duration: ~1:30**

**[SCENE: Title entrance]**
Support Vector Machines. SVM. This one is elegant.

**[SCENE: Two classes of data points]**
Two classes again. But this time, we're not just looking for ANY line that separates them.

**[SCENE: Multiple possible lines appearing]**
Watch -- this line works. So does this one. And this one. All of them correctly separate the data.

[PAUSE: 1s]

But which one is BEST?

**[SCENE: Maximum margin with parallel dashed lines expanding]**
SVM says: the best line is the one with the MAXIMUM margin. The widest possible gap between the line and the nearest data points on either side.

[EMPHASIS] Think of it like a road. You want the widest road possible between two groups. That gives you the most confidence.

**[SCENE: Support vectors highlighted with rings]**
And these closest points? They're called support vectors. They're the only points that actually matter. Move any other point, and the boundary doesn't change. But move a support vector, and everything shifts.

**[SCENE: Kernel trick - non-linear data lifting to 3D]**
But what if the data ISN'T linearly separable? What if one class is surrounded by the other?

This is where the kernel trick comes in. SVM takes the data and projects it into a HIGHER dimension. In 3D, what was impossible to separate with a line... becomes easy to separate with a plane. Then it projects back down.

Mathematically beautiful. Practically powerful.

---

## 07 - K-MEANS CLUSTERING (k-means.html)
**Duration: ~1:20**

**[SCENE: Title entrance]**
K-Means Clustering. Every algorithm so far has had labels. Someone told the algorithm "this is a cat, this is a dog."

K-Means has no labels. It finds structure in chaos.

**[SCENE: Uncolored gray data points]**
Look at this data. No colors. No categories. Just... points. Can you see the groups?

**[SCENE: Random centroids appearing]**
K-Means starts by dropping K random centroids. Just guesses. Could be anywhere.

**[SCENE: Assignment step - points coloring]**
Step one: every point looks at the centroids and joins the nearest one. Watch the colors flood in.

**[SCENE: Update step - centroids moving]**
Step two: each centroid moves to the center of its new group. Its actual average position.

**[SCENE: Iterate with counter]**
Now repeat. Assign. Update. Assign. Update.

Watch the centroids converge. Every iteration, they get closer to the true center of each cluster.

**[SCENE: Convergence flash]**
Until they stop moving. Converged.

[PAUSE: 1.5s]

From random noise to clean, meaningful groups. No labels needed.

**[SCENE: Elbow method chart]**
And how do you know the right K? The elbow method. Plot the error for different K values, and look for the bend. That's your answer.

---

## 08 - NEURAL NETWORKS (neural-networks.html)
**Duration: ~1:45**

**[SCENE: Title entrance with dramatic glow]**
Neural Networks. The one everyone talks about.

[PAUSE: 1s]

Every other algorithm in this video was invented decades ago. But neural networks are what's powering the AI revolution right now. Let's see why.

**[SCENE: Single neuron anatomy]**
It starts with a single neuron. Inputs come in, each multiplied by a weight. They get summed up, passed through an activation function, and out comes a number.

One neuron is simple. Almost useless on its own.

**[SCENE: Activation functions - ReLU and Sigmoid]**
The activation function is the secret sauce. Without it, the entire network would just be one giant linear equation -- no better than linear regression. The non-linearity is what gives neural networks their power.

**[SCENE: Full network building layer by layer]**
But you don't use one neuron. You use thousands. Arranged in layers.

Watch. Input layer. Hidden layer. Another hidden layer. Output layer. Every neuron in one layer connects to every neuron in the next.

**[SCENE: Forward propagation - signals flowing left to right]**
Data flows forward. Each connection has a weight. Each neuron fires based on its inputs. Layer by layer, the raw data gets transformed into a prediction.

**[SCENE: Backpropagation - red signals flowing backward]**
But the prediction is wrong at first. So the network calculates how wrong it was, and sends that error BACKWARD through every connection.

[EMPHASIS] This is backpropagation. The algorithm adjusts every single weight, a tiny amount, to make the prediction slightly better.

**[SCENE: Learning loop - loss curve dropping, epochs counting]**
Then it does it again. And again. Thousands of times.

Watch the loss drop. Epoch 1... 10... 100... The network is learning. With enough data and enough iterations, it can learn to recognize faces, translate languages, generate art, and write code.

[PAUSE: 2s]

And it all started with y equals mx plus b.

---

## OUTRO (index.html grid - all cards glowing/unlocked)
**Duration: ~30s**

**[SCENE: All 8 cards now fully lit and glowing]**

Eight algorithms. From a simple line to a brain-inspired network.

Linear regression draws the line. Logistic regression classifies. Trees make decisions. Forests make them better. KNN votes with neighbors. SVM maximizes margins. K-Means finds hidden groups. And neural networks... learn everything.

[PAUSE: 1.5s]

Every AI system you interact with is built on one or more of these ideas. Now you understand them.

[EMPHASIS] If this helped, subscribe. I'm going to keep breaking down complex ideas like this -- making the math visual, making the intuition click.

See you in the next one.

---

## TIMING SUMMARY

| Section | Duration | Website Page |
|---------|----------|-------------|
| Intro/Hook | 0:45 | index.html |
| 01 Linear Regression | 1:30 | linear-regression.html |
| 02 Logistic Regression | 1:30 | logistic-regression.html |
| 03 Decision Tree | 1:30 | decision-tree.html |
| 04 Random Forest | 1:20 | random-forest.html |
| Pattern Interrupt | 0:15 | index.html |
| 05 K-Nearest Neighbors | 1:20 | knn.html |
| 06 Support Vector Machine | 1:30 | svm.html |
| 07 K-Means Clustering | 1:20 | k-means.html |
| 08 Neural Networks | 1:45 | neural-networks.html |
| Outro | 0:30 | index.html |
| **TOTAL** | **~13:15** | |

## RECORDING NOTES

- Open each page in Chrome, full screen (F11), and screen record
- Each page auto-loops -- record at least 2 full loops and pick the best one
- For the intro/outro, record the index.html grid
- Record the pattern interrupt on index.html with the first 4 cards having been "visited"
- Voiceover should be recorded separately and synced in editing
- Each page's animation timing is designed to match the narration pacing above
- Speed up or slow down page animations if needed by adjusting the section duration constants in each HTML file
