卡bin查询，所给数据较杂乱。简化为在String[]中查找与给定的string最匹配的值。
最后解决办法，通过数据库来匹配，
SELECT * FROM `bus_card_bin` WHERE '6213462465616156' LIKE CONCAT(card_bin_origin,'%');
```
    public CardInfo compareCard(List<CardInfo> cardInfoList,String idCards,int index){
        if(!CollectionUtils.isEmpty(cardInfoList)&&index<10){
            for (Iterator<CardInfo> its = cardInfoList.iterator(); its.hasNext();) {
                CardInfo cardInfo = its.next();
                if(!cardInfo.getCardBin().substring(0,index).equals(idCards.substring(0,index))){
                    its.remove();
                }
            }
            if(cardInfoList.size() == 1){
                return cardInfoList.get(0);
            }
            return compareCard(cardInfoList,idCards,++index);
        }
        return null;
    }
```