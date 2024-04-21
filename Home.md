from statsmodels.stats.outliers_influence import variance_inflation_factor

from patsy import dmatrices

formula = "Y ~ A + B + C"

y, X = dmatrices(formula, df)

variance_inflation_factor(X.values, i) for i in range(X.shape[1])





from sklearn.linear_model import LinearRegression

from sklearn.linear_model import LogisticRegression

from sklearn.neighbors import KNeighborsClassifier

KNeighborsClassifier(n_neighbors=k)

from sklearn.tree import DecisionTreeClassifier

model = DecisionTreeClassifier(max_depth=5, random_state=1234)

model.feature_importances

from sklearn.cluster import KMeans

KMeans(n_clusters=3, random_state=1234, init='random', n_init=50)



from sklearn.metrics import accuracy_score

from sklearn.metrics import silhouette_score

silhouette_score(df, preds)

from sklearn.metrics import mean_squared_error



from sklearn.preprocessing import MinMaxScaler 

from sklearn.preprocessing import StandardScaler



from sklearn.model_selection import train_test_split



train_test_split(df, train_size=0.7, random_state=123)



from scipy.stats import pearsonr



y, X = dmatrices(formula, df, return_type='dataframe')



model = LogisticRegression(solver='newton-cg', C=100000, random_state=1234)

model.fit(X=, y=)

model.predict(X=)

C = accuracy_score(pred, )



scaler = MinMaxScaler()



RandomForestRegressor(random_state=1234, n_estimators=10, min_samples_leaf=10)



model = LinearRegression()

model.fit(x, y)

model.score(x, y)

model.coef_

model.intercept_





coef, p = pearsonr(df1, df2)



df.rank(methiod='min', ascending=False)



pd.get_dummies(df, columns=['UNIV_RATING'], drop_first=True)



pd.to_datetime('asdfasd').dt.hour

dt.minute

dt.second 



time_df.corr(method='pearson')



df.sort_values(['DATE']).reset_index(drop=True)



df.index[df['DATE'] == date]

reset_index()

set_index()

df.columns = []



pd.DataFrame(feature_importances, index=vars, columns=['importance']).reset_index().sort_values('importance', ascending=False) 



pd.pivot_table(index=['USER_ID', 'MARITAL_YN'], columns='PRD_CAT', values='PUR_AMT', aggfunc=sum, fill_value=0).reset_index()





df.iloc[:, 1:].groupby('MARITAL_YN').corr(method='pearson')



df.drop(columns='USER_ID').idxmax(axis=1)



pd.merge(left=df, right=df2, how='inner', on='USER_ID')

pd.merge(left=df, rigth=df2, left_on='member', right_on='name', how='inner')





결측치 관련 



df.notna()

df.isna().sum()

df.isna().sum(axis=1)

df.fillna(value={"Sepal_Length": 999})

df_na.fillna(value = 999)

df_na.fillna(value = {"Sepal_Width": df_na["Sepal_Width"].mean()})



df_na2.dropna(how = "all") 모든 행이 NaN인 행 삭제



pd.crosstab(df['A'], df['B'])

df.rename(columns={"A": "B"})



bike_sub = bike.iloc[:4, 9:11] # row 4개 

bike_sub = bike.loc[:4, "casual":"registered"] # row 5개



bike_sub.sum(axis = 1)



df.apply(func=sum)

df.apply(func=sum, axis=1)

df.apply(func=lambda x: round(x.mean()))





df['asdf'].str.slice(0,4)



dt.date

dt.year

dt.month

dt.hour

dt.weekday



pd.get_dummies(df, columns=['A'], drop_first=True)



기존 인덱스 번호를 따로 한 칼럼으로 저장하고 싶으면 reset_index()

인덱스 없애고 인덱스 재정렬 reset_index(drop=True)





pd.crosstab(df, df2, normalize=True)

pd.crosstab(df, df2, values=df2['price'], aggfunc=pd.Series.mean)

df.groupby(['cut', 'clarity'])['price'].mean().reset_index()

df.sort_values('price').head()

dia_agg.sort_values(["cut", "clarity"], ascending = [True, False]).head()





elec_melt = elec.melt(id_vars = ["YEAR", "MONTH", "DAY"])



get_dummies의 반대 같은 느낌?



elec_pivot = elec_melt.pivot(index = ["YEAR", "MONTH", "DAY"], 

                             columns = "variable", 

                             values = "value").reset_index()

elec_pivot



df61 = pd.concat([df6,pd.get_dummies(df6[['REGION','TYPE']], drop_first=True)], axis=1).drop(['REGION','DATE','TYPE'],axis=1)

df61['const']=1

???????

Index(['VOLUME', 'YEAR_NUM', 'MONTH', 'REGION_B', 'REGION_C', 'REGION_D',

       'TYPE_class2', 'const'],

      dtype='object')



# 3-3.

from statsmodels.api import OLS

lr6_3 = OLS(df61['PRICE'], df61[var6]).fit()

pred6 = lr6_3.predict(df61[var6])





from statsmodels.api import OLS

xtrain6 = df61[['VOLUME','const']]

ytrain6 = df61['PRICE']

lr6_6 = OLS(ytrain6, xtrain6).fit()

predict6 = lr6_6.predict(xtrain6)



from sklearn.linear_model import LinearRegression

lr6_3 = LinearRegression().fit(df61[var6], df61['PRICE'])

pred6 = lr6_3.predict(df61[var6])





df1 = df.pivot_table(index=['USER_ID', 'MARITAL_YN'], columns='PRD_CAT', values='PUR_AMT', aggfunc=sum, fill_value=0).reset_index()

df1.columns= ['USER_ID', 'MARITAL_YN', 'CAT1_AMT', 'CAT2_AMT', 'CAT3_AMT']

df.info()

<class 'pandas.core.frame.DataFrame'>

RangeIndex: 1281 entries, 0 to 1280

Data columns (total 5 columns):

 #   Column      Non-Null Count  Dtype

---  ------      --------------  -----

 0   USER_ID     1281 non-null   int64

 1   MARITAL_YN  1281 non-null   int64

 2   CAT1_AMT    1281 non-null   int64

 3   CAT2_AMT    1281 non-null   int64

 4   CAT3_AMT    1281 non-null   int64

dtypes: int64(5)

memory usage: 50.2 KB





df2 = df.pivot_table(index=['PRD_ID'], columns='AGE_GRP', values='PUR_AMT', aggfunc=sum, fill_value=0).reset_index()

df2.columns= ['PRD_ID', 'AGE1_AMT', 'AGE2_AMT', 'AGE3_AMT', 'AGE4_AMT', 'AGE5_AMT']



df3_cat = df.pivot_table(index='USER_ID', columns='PRD_CAT', values='PUR_AMT', aggfunc= 'sum', fill_value = 0).reset_index().rename_axis(None, axis=1)

df3_cat['PRF_CAT'] = df3_cat.drop(columns='USER_ID').idxmax(axis=1)





from sklearn.ensemble import AdaBoostClassifier 
from sklearn.tree import DecisionTreeClassifier 

clf_ab = AdaBoostClassifer(
	DecisionTreeClassifier(max_leaf_nodes=i),
	n_estimators=j,
	random_state=123
)
clf_ab.fit(df_train[X_cols], df_train['Class'])
prd_train = clf_ab.decision_function(df_train[X_cols])
prd_test = clf_ab.decision_function(df_test[X_cols])

roc_auc_score(df_train['Class']), prd_train)
roc_auc_score(df_test['Class'], prd_test)

from sklearn.ensemble import GradientBoostingRegressor

reg_gb = GradientBoostingRegressor(
            max_leaf_nodes=i,
            n_estimators=j,
            random_state=123,
            learning_rate = 1e-2
        )
reg_gb.fit(df_train[X_cols], df_train['Rings'])
prd_train = reg_gb.predict(df_train[X_cols])

from sklearn.metrics import roc_auc_score
from sklearn.pipeline import make_pipeline
from sklearn.linear_model import LogisticRegression
from sklearn.neighbors import KNeighborsClassifier
from sklearn.svm import SVC
from sklearn.tree import DecisionTreeClassifier 
from sklearn.ensemble import RandomForestClassifier, AdaBoostClassifier, GradientBoostingClassifier, VotingClassifier
from sklearn.model_selection import train_test_split, RepeatedStratifiedKFold, cross_validate





pd.merge(left_df, right_df, on='some_column', how='left|right|inner|outer')
- by default, pandas uses the 'inner' method


pd.Series
- to_numpy()
- to_string()
- to_frame()
- to_dict()


<Ridge, Lasso, ElasticNet>

from sklearn.linear_model import Ridge, Lasso, ElasticNet 

alphas = []
cont_cols = [col for col in df_train.columns if col != 'Sex' and col != 'Rings']
ct = ColumnTransformer([
	('std', StandardScaler(), cont_cols),
	('ohe', OneHotEncoder(drop='first'), ['Sex'])
])
for alpha in alphas:
	model = make_pipeline(ct, Ridge(alpha=alpha, random_state=123) # Ridge 대신 Lasso, ElasticNet
	# model = make_pipeline(ct, ElasticNet(alpha=alpha, l1_ratio=0.5, random_state=123))
	model.fit(df_train[X_cols], df_train[target])
	mean_squared_error(df_test[target], model.predict(df_test[X_cols]))

<LogisticRegression>

1. Binary classification

params = [1e-2, 1e-1, 1, 1e1, 1e2]

for param in params:
	model = make_pipeline(StandardScaler(), LogisticRegression(C=param, random_state=123, solver='lbfgs'))
	model.fit(df_train[X_cols], df_train[target])
	probs = model.predict_prob(df_test[X_cols])[:, 1]
	roc_test.append(roc_auc_score(df_test[target], probs))

params[np.argmin(roc_test)]

이진 분류일때 sklearn.linear_model.LogisticRegression의 decision_function은 Logit을 반환합니다

model.decision_function(df_test[X_cols])

2. Multinomial Classification
2-1. OVR (One-vs-rest)
model = make_pipeline(
	StandardScaler(),
	LogisticRegression(random_state=123, solver='lbfgs', multi_class='ovr'))
model.fit(df_train[X_cols], df_train['Sex'])
model[1].coef_, model[1].intercept_

2-2. multinomial

model = make_pipeline(
	StandardScaler(),
	LogisticRegression(random_state=123, solver='lbfgs', multi_class='multinomial'))
model.fit(df_train[X_cols], df_train['Sex'])
model[1].coef_, model[1].intercept_

one-vs-rest(OVR)과 multinomial 비교

- OVR에서는 각 평면들이 교차하는 영역에서의 부정확한 경계가 만들어질 수 있고, 이러한 문제는 클래스의 분포가 불균형할 때 심하게 나타납니다.
- 반면, OVR은 multinomial에 비해 직관적이며 해석이 용이합니다.

선형 모델의 단점
- 대상 변수와 입력 변수 간의 선형성을 지녀야 성능을 발휘
- 이상치에 민감


<Decision Trees>

가지치기 
- Pre-pruning(사전가지치기): 학습이전에 크기의 제한을 둠
- Post-pruning(사후가지치기): 학습후에 크기를 줄임

크기의 제한이 없다면 높은 모델의 복잡도로 인해 지나치게 높은 분산으로 인한 과적합이 발생

max_depth 나무가 성장할 수 있는 최대 깊이
max_leaf_nodes 최대 리프 노드 수, leaf-wise 방식으로 성정하게 됨
min_samples_split 분기를 위한 최소 샘플수
min_samples_leaf 리프 노드의 최소 샘플수
min_impurity_decrease 분기에 필요한 최소 불순도 차감
min_impurity_split  분기에 필요한 최소 불순도


의사 결정 나무의 단점
- 과적합에 대응하기 위한 모델의 최적화가 상대적으로 많이 필요합니다.
- 데이터의 작은 변화에도 모델의 출력 결과가 크게 변하기 쉽습니다.


<Feature Selection 방법>
https://velog.io/@do_genie/Feature-Selection

가장 큰 숫자를 지닌 입력변수 K개를 select함

SelectKBest(chi2, k=n) -> 범주형일때: target과 현 입력변수가 독립이면 삭제. 그렇지 않으면 연관성 있는 것이므로 포함

SelectKBest(get_corr, k=i) -> 입력변수가 연속형일때
특성과 타겟 간의 유의미한 차이를 검정하고 선택하는 방법


how to select the selection method
https://medium.com/@vatvenger/how-to-select-the-selection-method-c93e695da097



winning solutions of kaggle competitions
https://www.kaggle.com/code/sudalairajkumar/winning-solutions-of-kaggle-competitions
feature selection 
https://velog.io/@do_genie/Feature-Selection


feature selection 
hyperparameter tuning 


sunkusun

https://github.com/sunkusun9/DS_Lv3_elearning/blob/main/4-4.%20SVM.ipynb

Learning materials on kaggle 
https://www.kaggle.com/code/dansbecker/learning-materials-on-kaggle
feature engineering for house prices 
https://www.kaggle.com/code/ryanholbrook/feature-engineering-for-house-prices
restaurant data with consumer ratings 
https://www.kaggle.com/datasets/uciml/restaurant-data-with-consumer-ratings/data
titanic 
https://www.kaggle.com/competitions/titanic/overview
advanced data preprocessing 
https://www.kaggle.com/code/nkitgupta/advance-data-preprocessing
https://www.kaggle.com/code/kapturovalexander/kapturov-s-solution-of-ps-s4e4
EDA which makes sense
https://www.kaggle.com/code/ambrosm/pss4e4-eda-which-makes-sense

atomic - predicting molecular properties
https://www.kaggle.com/code/inversion/atomic-distance-benchmark
https://www.kaggle.com/code/cpmpml/ultra-fast-distance-matrix-computation
https://www.kaggle.com/competitions/champs-scalar-coupling

abalone regression 
https://www.kaggle.com/code/thiagomantuani/ps4e4-abalone-regression-baseline

chi-square test-of-independence 
https://www.pythonfordatascience.org/chi-square-test-of-independence-python/


