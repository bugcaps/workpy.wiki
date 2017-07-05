{
 "cells": [
  {
   "cell_type": "markdown",
   "metadata": {
    "collapsed": true
   },
   "source": []
  },
  {
   "cell_type": "code",
   "execution_count": 16,
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "Mean \t0.0538923076923\t\t0.0464159832226bounderies for 10 Equals percentiles \n",
      "[0.0057999999999999996, 0.024375000000000001, 0.044049999999999999, 0.064500000000000002, 0.4264]\n",
      "\n",
      "Unique label values\n",
      "{\"R\\\\n'\", \"M\\\\n'\"}\n",
      "\n",
      "count for \n",
      "[\"R\\\\n'\", \"M\\\\n'\"]\n",
      "[97, 111]\n"
     ]
    }
   ],
   "source": [
    "import urllib.request\n",
    "import urllib3\n",
    "import numpy as np\n",
    "import sys\n",
    "import pylab\n",
    "import scipy.stats as stats\n",
    "\n",
    "target_url=\"https://archive.ics.uci.edu/ml/machine-learning-databases/undocumented/connectionist-bench/sonar/sonar.all-data\"\n",
    "    \n",
    "data =urllib.request.urlopen(target_url)\n",
    "xList=[]\n",
    "labels=[]\n",
    "for line in data:\n",
    "    row =str(line).strip().split(\",\")\n",
    "    #        row =line        \n",
    "    #       print(type(row))\n",
    "    xList.append(row)\n",
    "\n",
    "nrow=len(xList)\n",
    "ncol=len(xList[1])\n",
    "\n",
    "type =[0]*3\n",
    "colCounts=[]\n",
    "colData=[]\n",
    "col=3\n",
    "for row in xList:\n",
    "  #  print(row[col])\n",
    "    colData.append(float(row[col]))\n",
    "\n",
    "colArray =np.array(colData)\n",
    "colMean =np.mean(colArray)\n",
    "colsd =np.std(colArray)\n",
    "sys.stdout.write(\"Mean \"+\"\\t\" + str(colMean) + \"\\t\\t\" + str(colsd))\n",
    "\n",
    "ntiles=4\n",
    "\n",
    "percentBdry=[]\n",
    "\n",
    "for i in range(ntiles+1):\n",
    "    percentBdry.append(np.percentile(colArray, i*(100)/ntiles))\n",
    "\n",
    "sys.stdout.write(\"bounderies for 10 Equals percentiles \\n\")\n",
    "\n",
    "print(percentBdry)\n",
    "\n",
    "sys.stdout.write(\"\\n\")\n",
    "\n",
    "col=60\n",
    "colData=[]\n",
    "for row in xList:\n",
    "    colData.append(row[col])\n",
    "\n",
    "unique =set(colData)\n",
    "sys.stdout.write(\"Unique label values\\n\")\n",
    "print(unique)\n",
    "\n",
    "catDict =dict(zip(list(unique),range(len(unique))))\n",
    "\n",
    "catCount=[0]*2\n",
    "for elt in colData:\n",
    "        catCount[catDict[elt]] +=1\n",
    "        \n",
    "sys.stdout.write(\"\\ncount for \\n\")\n",
    "print(list(unique))\n",
    "\n",
    "print(catCount)\n",
    "\n"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 2,
   "metadata": {},
   "outputs": [
    {
     "data": {
      "image/png": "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\nYII=\n",
      "text/plain": [
       "<matplotlib.figure.Figure at 0x25ed940e668>"
      ]
     },
     "metadata": {},
     "output_type": "display_data"
    }
   ],
   "source": [
    "import urllib.request\n",
    "import urllib3\n",
    "import numpy as np\n",
    "import sys\n",
    "import pylab\n",
    "import scipy.stats as stats\n",
    "\n",
    "target_url=\"https://archive.ics.uci.edu/ml/machine-learning-databases/undocumented/connectionist-bench/sonar/sonar.all-data\"\n",
    "    \n",
    "data =urllib.request.urlopen(target_url)\n",
    "xList=[]\n",
    "labels=[]\n",
    "for line in data:\n",
    "    row =str(line).strip().split(\",\")\n",
    "    #        row =line        \n",
    "    #       print(type(row))\n",
    "    xList.append(row)\n",
    "\n",
    "nrow=len(xList)\n",
    "ncol=len(xList[1])\n",
    "\n",
    "type =[0]*3\n",
    "colCounts=[]\n",
    "colData=[]\n",
    "col=3\n",
    "for row in xList:\n",
    "  #  print(row[col])\n",
    "    colData.append(float(row[col]))\n",
    "\n",
    "stats.probplot(colData,dist=\"norm\",plot=pylab)\n",
    "pylab.show()"
   ]
  }
 ],
 "metadata": {
  "kernelspec": {
   "display_name": "Python 3",
   "language": "python",
   "name": "python3"
  },
  "language_info": {
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "file_extension": ".py",
   "mimetype": "text/x-python",
   "name": "python",
   "nbconvert_exporter": "python",
   "pygments_lexer": "ipython3",
   "version": "3.6.1"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 2
}
