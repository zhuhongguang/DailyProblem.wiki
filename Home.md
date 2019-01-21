Welcome to the DailyProblem wiki!
得到开始时间，结束时间，排除日期。判断排除日期是否在销售期间，相应增加天数。
```
				Date sonStartSaleTime = infoInsertDto.getStartSaleTime();
				Date sonEndSaleTime = DateTimeUtils.getSubDate(infoInsertDto.getStartSaleTime(), infoInsertDto.getCycleSellDays());
				String[] exceptDays = infoInsertDto.getExceptDays().split(",");
				Date[] exceptDaysDate = new Date[exceptDays.length];
				for (int j = 0; j < exceptDays.length; j++) {
					exceptDaysDate[j] = DateTimeUtils.getDayByDateStr(exceptDays[j], "yyyy-MM-dd");
				}
				Arrays.sort(exceptDaysDate);
				if (sonEndSaleTime.getTime() > exceptDaysDate[0].getTime() || sonStartSaleTime.getTime() <= exceptDaysDate[exceptDays.length-1].getTime()) {
					for(int j=0;j<exceptDaysDate.length;j++){
						if(sonStartSaleTime.getTime()<=exceptDaysDate[j].getTime()&&exceptDaysDate[j].getTime()<=sonEndSaleTime.getTime()){
							sonEndSaleTime = DateTimeUtils.getSubDate(sonEndSaleTime,1);
							while(Arrays.binarySearch(exceptDaysDate,sonEndSaleTime)>0){
							    j=j+1;
								sonEndSaleTime = DateTimeUtils.getSubDate(sonEndSaleTime,1);
							}
						}
					}

				}
```
